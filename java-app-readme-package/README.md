# Java App: CI/CD Pipeline on AWS (Terraform, Ansible, Jenkins, Docker, EKS)

A Spring Boot Java application deployed through an automated CI/CD pipeline on AWS.
Infrastructure is created with **Terraform**, the Jenkins server is configured with **Ansible**,
and **Jenkins** builds the app and deploys it to **Amazon EKS**. A GitHub webhook starts the
pipeline on every push.

## Architecture

```
GitHub push -> Webhook -> Jenkins (EC2) -> Maven build -> Docker image -> Amazon ECR -> Amazon EKS
```

## Tech stack

| Tool | Purpose |
|---|---|
| Terraform | Creates the VPC, EC2 (Jenkins), ECR repository and EKS cluster |
| Ansible | Installs Java 21, Jenkins, Docker, Maven, Git, kubectl and AWS CLI on the server |
| Jenkins | Runs the CI/CD pipeline (defined in `Jenkinsfile`) |
| Maven | Builds the Spring Boot app into a jar |
| Docker | Packages the app into an image (`Dockerfile`) |
| Amazon ECR | Stores the Docker image |
| Amazon EKS | Runs the app on Kubernetes |
| GitHub Webhook | Triggers the Jenkins pipeline on each push |

---

## Step 1: Configure the AWS CLI

An IAM user (not root) is used for all AWS access.

![AWS CLI identity](docs/images/01-aws-cli-identity.png)

## Step 2: Provision infrastructure with Terraform

`terraform init`, `plan` and `apply` created 55 resources: VPC, subnets, security groups,
the Jenkins EC2 server, an ECR repository and an EKS cluster with a managed node group.

![Terraform apply complete](docs/images/02-terraform-apply-complete.png)

### Jenkins EC2 server and worker nodes

![EC2 instances](docs/images/03-ec2-instances.png)

![Jenkins server details](docs/images/04-ec2-jenkins-server.png)

### EKS cluster and node group

![EKS cluster active](docs/images/05-eks-cluster-active.png)

![EKS node group active](docs/images/06-eks-node-group-active.png)

### ECR repository

![ECR repository](docs/images/07-ecr-repository.png)

## Step 3: Configure the server with Ansible

I connected to the Jenkins server over SSH, installed Ansible, and ran a playbook that installs
Java 21, Jenkins, Docker, Maven, Git, kubectl and the AWS CLI.

![SSH into the server](docs/images/08-ssh-into-jenkins-server.png)

![Ansible installed](docs/images/09-ansible-installed.png)

## Step 4: Jenkins is running

![Jenkins dashboard](docs/images/10-jenkins-dashboard.png)

## Step 5: The Java application

Generated with Spring Initializr (Maven, Java 21, Spring Web), plus a simple `/hello` endpoint.

![Spring Initializr](docs/images/11-spring-initializr.png)

![HelloController](docs/images/12-hello-controller.png)

![Project structure](docs/images/13-project-structure.png)

## Step 6: Containerize with Docker

I built the image and tested it on the server first. The container maps port 8081 to the app's 8080.

![Docker build and run](docs/images/14-docker-build-and-run.png)

![App response in the browser](docs/images/15-app-in-browser.png)

## Step 7: Jenkins pipeline and GitHub webhook

The first manual build succeeded:

![Jenkins build 1](docs/images/16-jenkins-build-1.png)

The webhook points GitHub at Jenkins (`/github-webhook/`) and GitHub received a `200` response:

![GitHub webhook](docs/images/17-github-webhook.png)

A push to `main` triggers the pipeline:

![GitHub repo](docs/images/18-github-repo.png)

The pipeline deploys to EKS and the rollout completes successfully:

![Jenkins pipeline success](docs/images/19-jenkins-pipeline-success.png)

---

## Problems I solved

- **Free-tier instance types:** `t3.medium` was rejected on the free plan, so I switched to allowed
  types (`c7i-flex.large` for Jenkins, `t3.small` for EKS nodes) and removed the NAT gateway to cut cost.
- **Jenkins repository signing key:** the old key was no longer valid, so `apt` refused the repo.
  I switched to the new key.
- **Jenkins would not start:** `journalctl` showed Jenkins needed Java 21 but Java 17 was installed.
  I installed Java 21 and it started.
- **Docker permission denied:** the user was not in the `docker` group, fixed with `usermod -aG docker`.

## Cleanup

All AWS resources were removed afterwards with `terraform destroy` to avoid charges.


---

## Copyright

Copyright © 2026 Bhogireddy Sravanthi. All rights reserved.

This repository is shared for viewing and evaluation purposes only. Copying, modifying, or redistributing this project requires my permission.

