# Session Prompts and Responses

## Initial Prompt
**User:** Create the github workflow in `ci.yml`, so that it does the following, and in this order:
- Run the backend tests
- Builds the backend
- Deploys the backend to EC2

To deploy to EC2, we can follow the steps here:
https://lightrains.com/blogs/deploy-aws-ec2-using-github-actions/

Requirements:
- As stated above, the workflow should run the backend tests, then build the backend, then deploy it to EC2.
- You need to use Github Secrets for all sensitive variables. More precisely, we will use, at least, the secrets `EC2_SSH_KEY`, `HOST_DNS`, `TARGET_DIR`, and `USERNAME`. You can add others as needed, but you need to let me know which variables I need to add to github secrets.
- The pipeline should trigger whenever there is a push to a branch with an open pull request
- You need to document this prompt (and any follow-up questions/answers and prompts) in a file inside the prompts folder called "prompts-AGM.md"

---
**Assistant (Antigravity):** I will create the GitHub workflow as requested. I'll start by researching the backend structure to ensure the test and build steps are correct.

**User:** The user has approved this document (implementation_plan.md).

**Assistant (Antigravity):** I have implemented the GitHub Actions workflow in `.github/workflows/ci.yml`.

### Secrets to add to GitHub:
As per the requirement and the deployment tool used (`easingthemes/ssh-deploy`), you need to add the following secrets to your GitHub repository:

1. `EC2_SSH_KEY`: The content of your private key file (`.pem`) used to access the EC2 instance.
2. `HOST_DNS`: The public IPv4 DNS or IP address of your EC2 instance.
3. `USERNAME`: The SSH username (typically `ubuntu` for Ubuntu-based EC2 instances).
4. `TARGET_DIR`: The path on the EC2 instance where the code should be deployed (e.g., `/home/ubuntu/app`).

### Workflow Details:
- **Trigger**: Triggers on `pull_request` (opened, synchronize, reopened), which covers pushes to any branch with an open PR.
- **Jobs**:
  - `test`: Installs dependencies and runs `npm test` in the `backend` directory.
  - `build`: Depends on `test`, builds the backend using `npm run build`.
  - `deploy`: Depends on `build`, uses `rsync` via SSH to deploy the `backend/` folder to EC2.
