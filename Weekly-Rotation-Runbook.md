## 🚀 [Code Service Upgrade](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/harness-code)

### 🔼 Bump Canary UI Version in Code Service

#### **Steps to Follow**

1. **Pick the Latest Canary Tag**: Go to the [Docker Hub - opensource-ui](https://hub.docker.com/r/harness/opensource-ui/tags) and select the latest Canary micro front-end tag matching the pattern: `mfe.alpha.x`

2. **Raise a Pull Request**
   - Target the **QA release branch** for the week, named `release/code-api_x.x.x` from [Harness Code Branches](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/harness-code/branches).
   - Find the latest release branch in the [Code Release Tracker](https://harness.atlassian.net/wiki/spaces/CODE/pages/22261694491/2025+Sign+Off).
   - Use [PR #3349](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/harness-code/pulls/3349) as a reference.

3. **Update Dockerfiles**: Update the selected tag in `Dockerfile` file.

---

### 🚀 Platform UI MFE Release — Build & Deploy to QA and Prod0

#### 1. Trigger the Release Pipeline
Start the [platformUIRelease](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/all/orgs/PROD/projects/Harness_Commons/pipelines/platform_ui_release/pipeline-studio/?storeType=INLINE&stageId=test) pipeline. This pipeline builds and deploys the latest commit from the [platformUI](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/platformUI) repository to the **QA** environment.

#### 2. Run Sanity Tests (Automatic)
Once the QA deployment is complete, the [Relicx Sanity Test Suite](https://app.relicx.ai/bf729936-a307-4b82-b8e0-5f433a172c88/test-suites) automatically runs against the QA environment to validate the release.

#### 3. Promote to Production (prod0)
If all sanity tests pass successfully, the pipeline automatically:

- Identifies the deployed `platform-ui` service version from QA.
- Triggers the [**Sign Off**](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/all/orgs/PROD/projects/Harness/pipelines/Sign_Off/pipeline-studio/?storeType=REMOTE&connectorRef=&repoName=account.harness-pl-infra&branch=master) pipeline.
- Deploys the same version to the **Prod (prod0)** environment.

![Platform UI Release Pipeline](https://github.com/user-attachments/assets/9c26d3e1-b8b6-4b1e-878d-9a6f8e199a5e)