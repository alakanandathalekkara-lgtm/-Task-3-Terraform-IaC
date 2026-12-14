# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective

To understand Infrastructure as Code (IaC) by using Terraform to provision and manage a local Docker container running an Nginx web server.

## Tools and Technologies

- Terraform v1.17.3
- Docker Desktop
- Docker Engine
- Nginx
- Terraform Docker Provider (`kreuzwerker/docker`)

## Project Description

In this project, Terraform is used to automate the creation and management of a Docker container.
The Docker provider connects Terraform to Docker. 
Terraform downloads the Nginx image and creates a container named `terraform-nginx`.
The Nginx web server is accessible through the browser using:

`http://localhost:8081`

Port 8081 is used because port 8080 was already occupied by Jenkins.

## Project Files

```text
Task-3-Terraform-IaC/
│
├── main.tf
├── .terraform.lock.hcl
├── .gitignore
├── README.md
├── execution-logs.md
└── screenshots/
```

## Implementation Steps

1. Installed and verified Docker.
2. Installed Terraform.
3. Created the project directory.
4. Configured the Docker provider in `main.tf`.
5. Defined an Nginx Docker image resource.
6. Defined a Docker container resource.
7. Initialized Terraform using `terraform init`.
8. Reviewed infrastructure changes using `terraform plan`.
9. Created the Docker container using `terraform apply`.
10. Verified the running container using `docker ps`.
11. Accessed the Nginx welcome page through the browser.
12. Inspected Terraform resources using state commands.
13. Removed the infrastructure using `terraform destroy`.

## Terraform Commands Used

| Command                | Purpose                                                    |
| ---------------------- | ---------------------------------------------------------- |
| `terraform init`       | Initializes the Terraform project and downloads providers. |
| `terraform fmt`        | Formats Terraform configuration files.                     |
| `terraform plan`       | Previews the changes Terraform will make.                  |
| `terraform apply`      | Creates or updates the infrastructure.                     |
| `terraform state list` | Lists resources managed by Terraform.                      |
| `terraform show`       | Displays the current infrastructure state.                 |
| `terraform destroy`    | Removes Terraform-managed infrastructure.                  |

## Configuration Details

| Property       | Value              |
| -------------- | ------------------ |
| Container Name | terraform-nginx    |
| Docker Image   | nginx\:latest      |
| Container Port | 80                 |
| Host Port      | 8081               |
| Provider       | kreuzwerker/docker |

## Result

Successfully provisioned an Nginx Docker container using Terraform.

Verified that:

- The Docker container was running.
- The Nginx welcome page was accessible through the browser.
- Terraform state commands displayed the managed resources.
- Infrastructure cleanup was performed using Terraform.

## Conclusion

This task provided practical experience with Infrastructure as Code using Terraform. It demonstrated how to define, initialize, plan, provision, inspect, and destroy infrastructure through configuration files and command-line operations.
