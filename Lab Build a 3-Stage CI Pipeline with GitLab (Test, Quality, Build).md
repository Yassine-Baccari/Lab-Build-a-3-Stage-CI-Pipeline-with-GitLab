# Lab: Build a 3-Stage CI Pipeline with GitLab

*Hands-on lab for students: unit tests and coverage, SonarQube code quality, Docker build. Estimated duration: 2 hours.*

## 1. Goal of the lab

You will build a GitLab CI pipeline that runs automatically on every merge request. It has three stages, and each stage only starts if the previous one passed:

1. **test**: run unit tests and measure code coverage.
2. **quality**: send the code and the coverage report to SonarQube; fail if the Quality Gate fails.
3. **build**: build a Docker image of the application.

At the end you will be able to:

- explain what a pipeline, stage, job, runner, artifact and rule are;
- make an application testable and write unit tests with Jest;
- pass files between jobs with artifacts and `needs`;
- read a failed job log and fix the problem.

## 2. Architecture and prerequisites

| Component | Role | Address |
| --- | --- | --- |
| GitLab CE | Stores the code, runs the pipelines | http://localhost:8080 |
| GitLab Runner | Executes the jobs, one Docker container per job | container `gitlab-runner` |
| SonarQube | Analyses code quality and shows coverage | http://localhost:9000 |

Flow: *developer pushes a branch, opens a Merge Request, GitLab creates a pipeline, the Runner starts one container per job (node, sonar-scanner, docker).*

**Before you start, check:**

- The runner is registered, online (green) and has the tag `ci_cd`.
- In the runner `config.toml`, the Docker section contains `network_mode = "infra_default"` (so job containers can reach SonarQube by name) and the volume `/var/run/docker.sock:/var/run/docker.sock` (needed by stage 3).
- In GitLab, **Settings > CI/CD > Variables**, create two variables:
  - `SONAR_HOST_URL` = `http://sonarqube:9000`
  - `SONAR_TOKEN` = your SonarQube token (tick *Masked*, untick *Protected*)

**Vocabulary**

| Word | Meaning |
| --- | --- |
| Pipeline | The whole automated run, triggered by a push or a merge request |
| Stage | A group of jobs; stages run one after the other |
| Job | One task (a set of shell commands) executed in a container |
| Runner | The program that executes the jobs |
| Artifact | Files produced by a job, kept by GitLab and given to later jobs |
| Rules | Conditions that decide if a job runs |

## 3. The application

A small Node.js profile page: Express server + MongoDB. The user clicks **Edit Profile**, changes the fields, then clicks **Update Profile**.

```
app/                   <- Git repository root
  .gitlab-ci.yml       <- the pipeline (we build it in this lab)
  Dockerfile
  docker-compose.yaml
  app/
    index.html         <- page with the Edit / Update buttons
    server.js          <- Express routes
    package.json
    images/
```

Routes in `server.js`: `GET /` (page), `GET /profile-picture`, `GET /get-profile`, `POST /update-profile` (called by the Update button).

**Step 0.** Create a branch `Feature/ci_cd`, push it and open a Merge Request into the default branch. Every change below is committed to this branch. Each push creates a new pipeline that you can watch in **Build > Pipelines**.

## 4. Stage 1: test

**Why?** Bugs are cheaper to find early. Unit tests check small pieces of code in seconds, without a real database or browser. The coverage percentage tells us how much of the code the tests execute.

### 4.1 Changes in the application

**(a) `app/server.js`: make the server importable.** A test must load the app without starting a real server on port 3000. Replace the `app.listen(...)` block at the bottom:

```js
// BEFORE
app.listen(3000, function () {
  console.log('app listening on port 3000!');
});

// AFTER
module.exports = app;

if (require.main === module) {
  app.listen(3000, function () {
    console.log('app listening on port 3000!');
  });
}
```

`module.exports = app` lets tests import the app. `require.main === module` is true only when you run `node server.js`, so the Docker image still starts the server as before.

**(b) `app/__tests__/server.test.js`: test the backend.** MongoDB is replaced by a *mock* (a fake object), so no database is needed. Simplified version:

```js
const request = require('supertest');

const mockUpdateOne = jest.fn((query, values, options, cb) => cb(null, {}));
jest.mock('mongodb', () => ({
  MongoClient: {
    connect: jest.fn((url, options, cb) =>
      cb(null, {
        db: () => ({ collection: () => ({ updateOne: mockUpdateOne }) }),
        close: jest.fn(),
      })),
  },
}));

const app = require('../server');

test('POST /update-profile saves and returns the profile', async () => {
  const payload = { name: 'Jane', email: 'jane@example.com', interests: 'testing' };
  const res = await request(app).post('/update-profile').send(payload);
  expect(res.status).toBe(200);
  expect(res.body).toEqual({ ...payload, userid: 1 });
  expect(mockUpdateOne.mock.calls[0][0]).toEqual({ userid: 1 });
});
```

`supertest` sends fake HTTP requests to the app. The full file also tests `GET /`, `GET /profile-picture`, `GET /get-profile` (stored profile and empty profile) and form-encoded bodies.

**(c) `app/__tests__/frontend.test.js`: test the Update button.** `jsdom` simulates a browser. We load the real `index.html`, replace `fetch` with a fake, and click the buttons like a user:

```js
const { JSDOM } = require('jsdom');
const html = fs.readFileSync(path.join(__dirname, '..', 'index.html'), 'utf8');

const dom = new JSDOM(html, {
  runScripts: 'dangerously',
  beforeParse(window) { window.fetch = fetchMock; },   // no real network
});

// user clicks Edit, types new values, clicks Update
window.document.querySelector('#container .button').click();
window.document.getElementById('input-name').value = 'New Name';
window.document.querySelector('#container-edit .button').click();

// the button must send a POST with the form data
expect(JSON.parse(postCall[1].body)).toEqual({ name: 'New Name', email: '...', interests: '...' });
```

**(d) `app/jest.config.js`: configure tests and reports.**

```js
module.exports = {
  testEnvironment: 'node',
  testMatch: ['**/__tests__/**/*.test.js'],
  collectCoverageFrom: ['server.js'],
  coverageDirectory: 'coverage',
  coverageReporters: ['text', 'text-summary', 'lcov', 'cobertura'],
  coverageThreshold: {
    global: { statements: 70, branches: 50, functions: 70, lines: 70 },
  },
  reporters: ['default', ['jest-junit', { outputDirectory: '.', outputName: 'junit.xml' }]],
};
```

| Setting | Purpose |
| --- | --- |
| `coverageThreshold` | The job **fails** if coverage is lower than these percentages |
| `lcov` report | Read later by SonarQube (stage 2) |
| `cobertura` report | Shown by GitLab in the merge request |
| `jest-junit` > `junit.xml` | Test results displayed in the GitLab **Tests** tab |

### 4.2 Changes in the CI configuration

Create `.gitlab-ci.yml` at the repository root:

```yaml
stages:
  - test
  - quality
  - build

unit-tests:
  stage: test
  tags:
    - ci_cd
  image: node:20-alpine
  script:
    - cd app
    - npm ci
    - npm install --no-save jest@29 supertest@6 jsdom@22 jest-junit@16
    - npx jest --coverage --ci
    - sed -i 's#^SF:#SF:app/#' coverage/lcov.info
  coverage: '/^Statements\s*:\s*([\d.]+)%/'
  artifacts:
    when: always
    expire_in: 1 week
    paths:
      - app/coverage/
    reports:
      junit: app/junit.xml
      coverage_report:
        coverage_format: cobertura
        path: app/coverage/cobertura-coverage.xml
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

| Line | Explanation |
| --- | --- |
| `stages:` | Declares the stages and their **order** |
| `stage: test` | This job belongs to the first stage |
| `tags: [ci_cd]` | Only a runner with this tag can take the job |
| `image: node:20-alpine` | The container the job runs in (Node 20 is installed in it) |
| `npm ci` | Installs the exact dependencies from `package-lock.json` |
| `npm install --no-save ...` | Installs the test tools for this job only, without changing `package.json` |
| `npx jest --coverage --ci` | Runs all tests and creates the coverage reports |
| `sed -i ...` | Prefixes the file paths in `lcov.info` with `app/` so SonarQube finds the files (see stage 2) |
| `coverage:` | A regular expression that reads the coverage percentage from the log and shows it in GitLab |
| `artifacts:` | Saves the coverage folder and reports so other jobs and the merge request can use them |
| `when: always` | Upload the reports even if the tests fail, so you can see why |
| `rules:` | Run on merge requests and on the default branch only |

*Good practice (optional extension):* instead of `npm install --no-save`, run `npm install --save-dev jest supertest jsdom jest-junit` once on your PC and commit `package.json` and `package-lock.json`. Then the job only needs `npm ci` and `npm test`.

### 4.3 Verify

Push, then open the pipeline. You should see:

- the job `unit-tests` green, with **12 tests passed** and about **88 % statements** coverage in the log;
- the **Tests** tab of the pipeline listing every test;
- the coverage percentage on the job page.

**Questions**

1. Why do we mock MongoDB in unit tests?
2. What happens if you comment out one test and push? Which setting makes the job fail?
3. Why is `when: always` useful on the artifacts?

## 5. Stage 2: quality

**Why?** Tests prove behaviour; static analysis finds bugs, vulnerabilities, code smells and duplicated code. SonarQube also shows the coverage and applies a **Quality Gate**: a set of conditions the code must meet.

### 5.1 Changes in the application repository

Create `sonar-project.properties` at the repository root. It tells the scanner what to analyse:

```
sonar.sources=app
sonar.exclusions=app/node_modules/**,app/coverage/**,app/__tests__/**,app/images/**
sonar.tests=app/__tests__
sonar.test.inclusions=app/__tests__/**/*.test.js
sonar.javascript.lcov.reportPaths=app/coverage/lcov.info
```

| Property | Meaning |
| --- | --- |
| `sonar.sources` | Folder with the source code to analyse |
| `sonar.exclusions` | Files that must not be analysed (dependencies, reports, images) |
| `sonar.tests` | Where the test files are |
| `sonar.javascript.lcov.reportPaths` | The coverage report produced by Jest in stage 1 |

### 5.2 Changes in the CI configuration

```yaml
sonarqube-check:
  stage: quality
  needs: ['unit-tests']
  tags:
    - ci_cd
  image:
    name: sonarsource/sonar-scanner-cli:latest
    entrypoint: ['']
  script:
    - sonar-scanner
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.token=$SONAR_TOKEN
      -Dsonar.qualitygate.wait=true
      -Dsonar.projectKey=$CI_PROJECT_PATH_SLUG
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

| Line | Explanation |
| --- | --- |
| `needs: ['unit-tests']` | Starts after `unit-tests` **and downloads its artifacts** (the `app/coverage/` folder) |
| `entrypoint: ['']` | The scanner image has its own entrypoint; we clear it so GitLab can run our script |
| `-Dsonar.host.url` | Address of the SonarQube server (variable defined in section 2) |
| `-Dsonar.token` | Secret token used to authenticate (masked in the logs) |
| `-Dsonar.qualitygate.wait=true` | The job waits for the analysis result and **fails if the Quality Gate fails** |
| `-Dsonar.projectKey=$CI_PROJECT_PATH_SLUG` | Unique project name built from the GitLab project path |

**Why the `sed` line is in stage 1.** Jest writes paths relative to `app/` (for example `SF:server.js`), but SonarQube works from the repository root and expects `app/server.js`. The `sed` command fixes the paths. We run it in `unit-tests` because that container runs as root; in the scanner container the artifact folder is read-only for the scanner user (error *Permission denied*).

### 5.3 Verify

- The job `sonarqube-check` is green.
- Open SonarQube, find the project and check the **Coverage** value (about 88 %), the **Quality Gate** status and the list of issues.

**Questions**

1. What does `needs` do compared with simply relying on stage order?
2. What happens to the pipeline if the Quality Gate fails? Which option causes this?
3. Why can `SONAR_HOST_URL` not be `http://localhost:9000` inside a job?

## 6. Stage 3: build

**Why?** If the code is tested and clean, we package it. A Docker image contains the application and everything it needs to run, so it behaves the same on every machine.

### 6.1 The existing Dockerfile

```
FROM node:13-alpine
RUN mkdir -p /home/app
COPY ./app /home/app
WORKDIR /home/app
RUN npm install
CMD ["node", "server.js"]
```

| Instruction | Meaning |
| --- | --- |
| `FROM` | Base image with Node installed |
| `COPY ./app /home/app` | Copies the application into the image |
| `WORKDIR` | Default folder for the next commands |
| `RUN npm install` | Installs the dependencies at build time |
| `CMD` | Command executed when a container starts |

Note: `node:13` is very old and has known vulnerabilities. A good improvement exercise is to move to `node:20-alpine`.

### 6.2 Changes in the CI configuration

```yaml
docker-build:
  stage: build
  needs: ['sonarqube-check']
  tags:
    - ci_cd
  image: docker:cli
  script:
    - docker build -t $CI_PROJECT_PATH_SLUG:$CI_COMMIT_SHORT_SHA -f Dockerfile .
    - docker image ls $CI_PROJECT_PATH_SLUG
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

| Line | Explanation |
| --- | --- |
| `image: docker:cli` | Container that contains the `docker` command |
| `needs: ['sonarqube-check']` | The image is built only if the quality stage passed |
| `docker build -t name:tag` | Builds the image; the tag is the short commit id, so every commit gives a different image |
| `-f Dockerfile .` | Dockerfile to use, and the build context (the repository) |
| `docker image ls` | Lists the image to prove that it exists |

The job talks to the Docker engine of the host through the socket `/var/run/docker.sock`, which is why the runner configuration needs that volume (section 2). Without it you get *Cannot connect to the Docker daemon*.

### 6.3 Verify

The three jobs are green. On the host, run `docker images` and look for your project image with the commit tag.

## 7. Rules: when does the pipeline run?

```yaml
rules:
  - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
  - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

- **First rule**: run in merge request pipelines. The developer sees the result *before* merging.
- **Second rule**: run when code reaches the default branch (usually `main`), for example after a merge. This keeps the SonarQube main-branch analysis up to date.
- A plain push to a feature branch without a merge request does **not** start these jobs.

Recommended setting: **Settings > Merge requests > Pipelines must succeed**. Then a failing test, low coverage or a failed Quality Gate blocks the merge.

## 8. The complete .gitlab-ci.yml

```yaml
stages:
  - test
  - quality
  - build

unit-tests:
  stage: test
  tags: [ci_cd]
  image: node:20-alpine
  script:
    - cd app
    - npm ci
    - npm install --no-save jest@29 supertest@6 jsdom@22 jest-junit@16
    - npx jest --coverage --ci
    - sed -i 's#^SF:#SF:app/#' coverage/lcov.info
  coverage: '/^Statements\s*:\s*([\d.]+)%/'
  artifacts:
    when: always
    expire_in: 1 week
    paths:
      - app/coverage/
    reports:
      junit: app/junit.xml
      coverage_report:
        coverage_format: cobertura
        path: app/coverage/cobertura-coverage.xml
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

sonarqube-check:
  stage: quality
  needs: ['unit-tests']
  tags: [ci_cd]
  image:
    name: sonarsource/sonar-scanner-cli:latest
    entrypoint: ['']
  script:
    - sonar-scanner
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.token=$SONAR_TOKEN
      -Dsonar.qualitygate.wait=true
      -Dsonar.projectKey=$CI_PROJECT_PATH_SLUG
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

docker-build:
  stage: build
  needs: ['sonarqube-check']
  tags: [ci_cd]
  image: docker:cli
  script:
    - docker build -t $CI_PROJECT_PATH_SLUG:$CI_COMMIT_SHORT_SHA -f Dockerfile .
    - docker image ls $CI_PROJECT_PATH_SLUG
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

## 9. Troubleshooting: errors you may meet

| Message in the job log | Cause | Fix |
| --- | --- | --- |
| `Error: no test specified` | The `npm test` script in `package.json` is still the default placeholder | Run Jest with `npx jest` in the job, or change the `test` script |
| `sed: couldn't open temporary file ... Permission denied` | The scanner user cannot write in the artifact folder | Run `sed` in the `unit-tests` job (root) |
| `Failed to query server version ... failed: null` | The scanner cannot reach SonarQube | Check `SONAR_HOST_URL` (with `http://`, no `localhost`) and the runner `network_mode` |
| `Cannot connect to the Docker daemon` | The job has no access to Docker | Add the docker.sock volume in the runner `config.toml` and restart the runner |
| Job stays *pending* | No runner has the tag `ci_cd` | Add the tag to the runner in GitLab |
| Coverage is 0 % in SonarQube | Paths in `lcov.info` do not match the source paths | Check the `sed` line and `sonar.javascript.lcov.reportPaths` |
| `chgrp: Operation not permitted` when starting GitLab | Data folders are on a Windows drive (`/mnt/c`) | Use the WSL filesystem or Docker named volumes |

## 10. Exercises and evaluation

**Practical tasks**

1. Break a test on purpose (change an expected value), push, and observe which stage stops and which jobs are skipped. Then fix it.
2. Raise `coverageThreshold` to 95 % and observe the failure. Add tests for the error paths of `server.js` to pass again.
3. Add an unused variable to `server.js` and find the issue reported by SonarQube.
4. Change the base image of the Dockerfile to `node:20-alpine` and check that the build still passes.
5. Enable *Pipelines must succeed* and try to merge a merge request with a failing pipeline.

**Deliverables**

- A screenshot of the green pipeline with the three stages.
- A screenshot of the SonarQube project page (coverage and Quality Gate).
- Your `.gitlab-ci.yml` and a short explanation (5 lines) of each job.

**Grading grid**

| Criterion | Points |
| --- | --- |
| Application made testable and tests written (backend + Update button) | 5 |
| Stage test works, with coverage and reports | 4 |
| Stage quality works (SonarQube, Quality Gate) | 4 |
| Stage build works (Docker image created) | 3 |
| Rules and merge request workflow | 2 |
| Explanations and answers to the questions | 2 |
