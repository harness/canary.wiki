## 🚀 [Code Service Upgrade](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/harness-code)

### 🔼 Bump Canary UI Version in Code Service

#### **Steps to Follow**

1. **Pick the Latest Canary Tag**  
   Go to the [Docker Hub - opensource-ui](https://hub.docker.com/r/harness/opensource-ui/tags) and select the latest Canary micro front-end tag matching the pattern: `mfe.alpha.x`

2. **Raise a Pull Request**
   - Target the **QA release branch** for the week, named `release/code-api_x.x.x`.
   - Find the latest release branch in the [Code Release Tracker](https://harness.atlassian.net/wiki/spaces/CODE/pages/22261694491/2025+Sign+Off).
   - Use [PR #3349](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/harness-code/pulls/3349) as a reference.

3. **Update Dockerfiles**
   Update the selected tag in both files:
   - `Dockerfile`
   - `Dockerfile.alpine`

---

## 🚀 Platform UI MFE Release - Build and Deploy to QA/Prod0

- Run [platformUIRelease](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/all/orgs/PROD/projects/Harness_Commons/pipelines/platform_ui_release/pipeline-studio/?storeType=INLINE&stageId=test) pipeline. It builds and and deploys the latest commit SHA from [platformUI](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/platformUI) repo.
Note: For Prod0 deployment, manual approval is needed. We are working on automating this as well.