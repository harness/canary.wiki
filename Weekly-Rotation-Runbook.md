## [Code Service](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/harness-code) Upgrade

### Bump Canary UI Version in Code Service

**Steps to follow**

1. **Pick the Latest Canary Tag**: Visit [[Docker Hub - opensource-ui](https://hub.docker.com/r/harness/opensource-ui/tags)](https://hub.docker.com/r/harness/opensource-ui/tags) and pick the latest tag for Canary Micro front-end, matching the pattern `mfe.alpha.x`.

2. **Raise a Pull Request**  
   - Target the **QA release branch** for the week:  `release/code-api_x.x.x`. 
   - You can find the latest release branch in the [Code Release Tracker](https://harness.atlassian.net/wiki/spaces/CODE/pages/22261694491/2025+Sign+Off).
   - Sample PR for reference [PR #3349](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/harness-code/pulls/3349).

3. **Update Dockerfiles**: Update the selected tag in both:  
     - `Dockerfile`  
     - `Dockerfile.alpine`

---

## [platformUI](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/platformUI) MFE Upgrade

### 1. Create Release Branch and Deploy to QA

Run the [Branching_AND_Release](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/all/orgs/PROD/projects/Harness/pipelines/Branching_AND_Release/pipeline-studio/?storeType=REMOTE&connectorRef=org.harnessplinfra&repoName=harness-pl-infra&branch=master) pipeline to:

- Create a release branch  
- Dockerize the build  
- Deploy it to the [QA](https://qa.harness.io/) environment (and QA0 as well).

💡 **Tip**: See the [Sample Execution](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/all/orgs/PROD/projects/Harness/pipelines/Branching_AND_Release/executions/ThhksrOsTTqseqzqLfS0LQ/inputs?connectorRef=org.harnessplinfra&repoName=harness-pl-infra&branch=master&storeType=REMOTE&stage=uoAZv_mlQB-jc-W0RqSn6g) for correct pipeline inputs to specify for `platform-ui` service.

---

### 2. Pipeline Input Options

You can run the above pipeline with the following input values for `Services`:

- `platform-ui@<:commit-sha>`
- `platform-ui@<:branch-name>`

> Specifying the `Release_Type` as `MINOR` will create a `PATCH` version — and so on depending on the chosen release type.