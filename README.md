# GitHub Actions — Self-Hosted Runner on AWS EC2

## Overview

This project demonstrates how to configure an AWS EC2 instance as a GitHub Actions self-hosted runner using Amazon Linux 2023.

Instead of using a temporary GitHub-hosted runner, we use our own EC2 instance to execute CI/CD pipelines.

## Architecture

```text
GitHub Repository
        │
        ▼
GitHub Actions Workflow
        │
        │ HTTPS (Port 443)
        ▼
AWS EC2 Self-Hosted Runner
        │
        ▼
Pipeline Execution
```

## Prerequisites

- AWS EC2 instance running Amazon Linux 2023.
- GitHub repository.
- SSH or SSM access to EC2.
- Outbound internet connectivity.
- GitHub runner registration token.

## 1. Update OS and Install Dependencies

```bash
sudo dnf update -y
sudo dnf install -y git curl tar gzip libicu
```

## 2. Create Runner Directory

```bash
mkdir actions-runner
cd actions-runner
```

## 3. Download and Extract the Runner

```bash
curl -o actions-runner-linux-x64-2.336.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.336.0/actions-runner-linux-x64-2.336.0.tar.gz

tar xzf actions-runner-linux-x64-2.336.0.tar.gz
```

> Use the current runner download commands provided by GitHub when performing a new installation.

## 4. Register the Self-Hosted Runner

Navigate to the GitHub repository:

```text
Settings
   → Actions
      → Runners
         → New self-hosted runner
```

Select Linux and the appropriate CPU architecture.

Copy the registration token and configure the runner.

```bash
./config.sh \
  --url https://github.com/USERNAME/REPOSITORY \
  --token REGISTRATION_TOKEN \
  --labels amazonlinux,dev \
  --name ec2-runner
```

- `--url`: GitHub repository URL.
- `--token`: Temporary runner registration token.
- `--labels`: Custom labels used to select the runner.
- `--name`: Name of the self-hosted runner.

## 5. Start the Runner

### Method 1: Start Manually

```bash
./run.sh
```

The runner will start listening for GitHub Actions jobs.

### Method 2: Run as a Background Service (Recommended)

```bash
sudo ./svc.sh install
sudo ./svc.sh start
```

> Use either the manual method or the service method, not both simultaneously.

## 6. Verify Runner Status

Check the service status:

```bash
sudo ./svc.sh status
```

Check the runner process inside EC2:

```bash
ps -ef | grep '[R]unner.Listener'
```

Verify the runner from GitHub:

```text
Repository → Settings → Actions → Runners
```

An **Idle** status indicates that the runner is connected and available to execute jobs.

## 7. Execute the Workflow

The GitHub Actions workflow files are already available in the repository under:

```text
.github/workflows/self-hosted-runner.yml
```

Navigate to the Actions tab, select the required workflow and trigger it according to its configured event.

The registered self-hosted runner will execute jobs that match its configured labels.

## Complete Runner Setup — Single Code Block

Copy and execute the following commands on your EC2 instance. Replace `REGISTRATION_TOKEN` with the fresh registration token generated from GitHub.

```bash
# 1. Update OS and install dependencies
sudo dnf update -y
sudo dnf install -y git curl tar gzip libicu

# 2. Create runner directory
mkdir actions-runner
cd actions-runner

# 3. Download the runner
curl -o actions-runner-linux-x64-2.336.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.336.0/actions-runner-linux-x64-2.336.0.tar.gz

# 4. Extract the runner
tar xzf actions-runner-linux-x64-2.336.0.tar.gz

# 5. Configure the runner
./config.sh \
  --url https://github.com/ShoaibAlibhat19/githun-actions-runner \
  --token REGISTRATION_TOKEN \
  --labels amazonlinux,dev \
  --name ec2-runner \
  --unattended

# 6. Install runner as a service
sudo ./svc.sh install

# 7. Start the runner service
sudo ./svc.sh start

# 8. Check runner service status
sudo ./svc.sh status

# 9. Verify runner process
ps -ef | grep '[R]unner.Listener'
```

### Notes

- Replace `REGISTRATION_TOKEN` with a valid registration token.
- Change the repository URL if using a different repository.
- Execute the commands as a normal user, not as root.
- The `--unattended` flag enables non-interactive configuration.
- Verify that the specified runner version is still supported.
- Never expose registration tokens in GitHub repositories.


## 8. AWS Authentication

If the pipeline uses Terraform, AWS CLI or Python Boto3 to interact with AWS resources, AWS authentication must be configured separately.

Supported authentication methods:

| Method | Description |
|---|---|
| IAM Role | Attach an IAM role with the required permissions to EC2. |
| OIDC | Assume an AWS IAM role using temporary credentials. |
| Access Keys | Use IAM user credentials stored in GitHub Secrets. |

For self-hosted runners on EC2, an attached IAM role or OIDC is preferred over long-term access keys.

## 9. Managing the Runner

| Command | Purpose |
|---|---|
| `sudo ./svc.sh install` | Install runner service. |
| `sudo ./svc.sh start` | Start runner service. |
| `sudo ./svc.sh status` | Check runner status. |
| `sudo ./svc.sh stop` | Stop runner service. |
| `sudo ./svc.sh uninstall` | Uninstall runner service. |

## GitHub-Hosted vs Self-Hosted Runners

| Feature | GitHub-Hosted | Self-Hosted |
|---|---|---|
| Managed by | GitHub | User |
| Environment | Temporary | User-managed |
| Software installation | Preinstalled or workflow setup | Manual or workflow setup |
| Local file persistence | Temporary | Can persist |
| Maintenance | GitHub | User |
| Customization | Limited | Greater control |
| EC2 IAM role authentication | Not supported | Supported on EC2 |

## Important Points

- GitHub Actions runners communicate with GitHub through outbound HTTPS on port 443.
- GitHub does not require an SSH private key to execute jobs on a registered runner.
- SSH or SSM can be used for the initial EC2 configuration.
- Required tools must be installed on the runner or configured during workflow execution.
- Terraform remote state using an S3 backend is recommended even when using a self-hosted runner.
- Never expose runner registration tokens or AWS credentials in workflow files.
- Use least-privilege IAM permissions.
- Avoid running untrusted workflows on persistent self-hosted runners.

## Technologies Used

- GitHub Actions
- AWS EC2
- Amazon Linux 2023
- Linux
- YAML
- Bash
- AWS IAM

## Author

**Shoaib Ali Bhat**

Cloud & DevOps Engineer
