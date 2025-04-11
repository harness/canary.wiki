### ✅ Bump Canary UI Version in Code Service

**Steps:**

1. **Pick the Latest Canary Tag**  
   Visit [[Docker Hub - opensource-ui](https://hub.docker.com/r/harness/opensource-ui/tags)](https://hub.docker.com/r/harness/opensource-ui/tags) and pick the latest tag for Canary Micro front-end, matching the pattern:  
   `mfe.alpha.x`

2. **Raise a Pull Request**  
   - Target the **QA release branch** for the week:  `release/code-api_x.x.x`. 
   - You can find the latest release branch in the [Code Release Tracker (https://harness.atlassian.net/wiki/spaces/CODE/pages/22261694491/2025+Sign+Off).
   - Sample PR for reference [PR #3349](https://harness0.harness.io/ng/account/l7B_kbSEQD2wjrM7PShm5w/module/code/orgs/PROD/projects/Harness_Commons/repos/harness-code/pulls/3349).



3. **Update Dockerfiles**  
   - Update the selected tag in both:  
     - `Dockerfile`  
     - `Dockerfile.alpine`
