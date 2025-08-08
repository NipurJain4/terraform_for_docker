Terraform Docker Container Provisioning
This project demonstrates how to use Terraform to provision a local Docker container using Infrastructure as Code (IaC) principles.
Tools Used
- Terraform (https://www.terraform.io/)
- Docker (https://www.docker.com/)
Files Included
- provider.tf – Configures the Docker provider.
- main.tf – Defines the Docker image and container resources.
- README.md – Project documentation.
Prerequisites
Make sure the following are installed on your machine:
- Terraform (v1.0 or above)
- Docker (and Docker daemon should be running)
How to Use
1. Clone the Repository
git clone https://github.com/your-username/terraform-docker-container.git
cd terraform-docker-container
2. Initialize Terraform
terraform init
Initializes the working directory and downloads the required provider plugins.
3. Preview the Plan
terraform plan
Shows what actions Terraform will perform before making changes.
4. Apply the Configuration
terraform apply
This will:
- Pull the Docker image (e.g., nginx by default).
- Create a running container from it.
5. Verify the Container
docker ps
You should see your container running.
6. View Terraform State
terraform state list
Displays the current resources being managed by Terraform.
7. Destroy the Infrastructure
terraform destroy
This will stop and remove the Docker container.
Sample Resource Overview
Here's a high-level idea of what the Terraform configuration does:
- Uses the Docker provider
- Pulls an image like nginx
- Creates a Docker container from that image
Example Output
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

docker_container_name = "nginx_container"
Author
Nipur Jain
Aspiring DevOps Engineer
License
This project is open source and available under the MIT License.
