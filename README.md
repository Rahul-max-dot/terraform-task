# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
Provision a local Docker container (Nginx) using Terraform and the Docker provider.

## Tools Used
- Terraform `<paste output of: terraform -version>`
- Docker `<paste output of: docker --version>`
- AWS EC2 (Linux) as the working environment

## Prerequisites
- Docker installed and running
- Terraform installed
- Internet access to download the Docker provider and the Nginx image

## Project Files
| File / Folder | Description |
|---|---|
| `main.tf` | Terraform code: Docker provider, Nginx image, container |
| `.terraform.lock.hcl` | Locks the Docker provider version |
| `.gitignore` | Keeps state files and provider binaries out of Git |
| `logs/` | Execution logs of every command |
| `screenshots/` | Terminal screenshots as proof of execution |

## Explanation of main.tf
- **`terraform` block:** declares the required provider, `kreuzwerker/docker`.
- **`provider "docker"`:** connects Terraform to the local Docker daemon.
- **`docker_image` resource:** pulls the `nginx:latest` image.
- **`docker_container` resource:** creates a container named `terraform-nginx` from that image and maps host port 8080 to container port 80. It references the image (`docker_image.nginx.image_id`), so Terraform creates the image first. This is an implicit resource dependency.

## How to Run
```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
docker ps
curl -I http://localhost:8080
terraform destroy
```

## Steps Performed

1. **Initialize:** downloads the Docker provider
   ```bash
   terraform init
   ```
2. **Validate:** checks the syntax
   ```bash
   terraform validate
   ```
3. **Plan:** previews the changes (2 resources to add)
   ```bash
   terraform plan
   ```
4. **Apply:** creates the Nginx image and container
   ```bash
   terraform apply
   ```
5. **Check state**
   ```bash
   terraform state list
   terraform state show docker_container.nginx
   ```
6. **Verify the container**
   ```bash
   docker ps
   curl -I http://localhost:8080
   ```
7. **Destroy:** removes all resources
   ```bash
