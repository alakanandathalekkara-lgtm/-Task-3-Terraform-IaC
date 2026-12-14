# Terraform Execution Logs

## 1. Docker Verification

**Command:**
```bash
docker run hello-world
```

**Result:** Docker successfully downloaded and executed the Hello World container.

## 2. Terraform Version

**Command:**
```bash
terraform --version
```

**Result:** Terraform v1.17.3 installed successfully.

## 3. Terraform Initialization

**Command:**
```bash
terraform init
```

**Result:** Terraform initialized successfully and installed the Docker provider.

## 4. Terraform Formatting

**Command:**
```bash
terraform fmt
```

**Result:** Terraform configuration formatting checked.

## 5. Terraform Plan

**Command:**
```bash
terraform plan
```

**Result:** Terraform displayed the proposed infrastructure changes.

## 6. Terraform Apply

**Command:**
```bash
terraform apply
```

**Result:** Successfully created the Nginx Docker image and container.

## 7. Docker Container Verification

**Command:**
```bash
docker ps
```

**Result:** Verified that the `terraform-nginx` container was running.

## 8. Nginx Verification

**Browser URL:**
```text
http://localhost:8081
```

**Result:** Nginx welcome page displayed successfully.

## 9. Terraform State Verification

**Commands:**
```bash
terraform state list
terraform show
```

**Result:** Verified Terraform-managed Docker resources and their configuration.

## 10. Infrastructure Cleanup

**Command:**
```bash
terraform destroy
```

**Result:** To be confirmed after completing the destroy operation.
