# GCP-Custom-VPC-Network-Compute-Infrastructure-Terraform-Manual-Guide-

Here is a complete, unified `README.md` file formatted for your GitHub repository. It integrates the **manual CLI/console steps** with the **Terraform scripts** based on your Google Cloud networking and compute configuration labs.

---

```markdown
# GCP Custom VPC Network & Compute Infrastructure (Terraform & Manual Guide)

This repository contains Infrastructure as Code (Terraform) configurations alongside manual operational walkthroughs for deploying and managing custom Virtual Private Cloud (VPC) networks, subnets, firewall rules, and Compute Engine instances on Google Cloud Platform (GCP).

---

## 📁 Repository Structure

```text
.
├── README.md             # Complete manual steps and documentation
├── main.tf               # Terraform infrastructure configuration
├── variables.tf          # Terraform input variables
└── outputs.tf            # Terraform deployment outputs

```

---

## 🛠️ Part 1: Manual Step-by-Step Guide (gcloud CLI)

If you prefer provisioning resources manually via Google Cloud Shell, follow these steps:

### Task 1: Create a Custom VPC Network

1. Open **Cloud Shell** in your Google Cloud console.


2. Run the following command to create a custom-mode network named `labnet`:
```bash
gcloud compute networks create labnet --subnet-mode=custom

```



### Task 2: Create a Subnet

1. Create a sub-network (`labnet-sub`) inside your custom network specifying your target region and private CIDR block:
```bash
gcloud compute networks subnets create labnet-sub \
  --network labnet \
  --region "us-west1" \
  --range 10.0.0.0/28

```



### Task 3: View Networks and Subnets

1. List all available networks to verify your setup:
```bash
gcloud compute networks list

```


2. List subnets to verify your configuration:
```bash
gcloud compute networks subnets list

```



---

## ⚙️ Part 2: Terraform Infrastructure as Code

To deploy this infrastructure automatically using Terraform, use the configuration files provided below.

### `main.tf`

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}

# 1. Custom VPC Network
resource "google_compute_network" "vpc_network" {
  name                    = var.network_name
  auto_create_subnetworks = false
  mtu                     = 1460
}

# 2. Custom Subnetwork
resource "google_compute_subnetwork" "default" {
  name          = var.subnet_name
  ip_cidr_range = var.subnet_cidr
  region        = var.region
  network       = google_compute_network.vpc_network.id
}

# 3. Firewall Rule for App Traffic & SSH
resource "google_compute_firewall" "allow_app_traffic" {
  name    = "allow-app-traffic"
  network = google_compute_network.vpc_network.name

  allow {
    protocol = "tcp"
    ports    = ["22", "8080"]
  }

  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["ssh", "http-server"]
}

# 4. Compute Engine Instance with Flask
resource "google_compute_instance" "default" {
  name         = "flask-vm"
  machine_type = "f1-micro"
  zone         = var.zone
  tags         = ["ssh", "http-server"]

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }

  metadata_startup_script = <<-EOT
    sudo apt-get update;
    sudo apt-get install -yq build-essential python3-pip rsync;
    pip install flask;
  EOT

  network_interface {
    subnetwork = google_compute_subnetwork.default.id
    access_config {
      # Ephemeral public IP
    }
  }
}

```

### `variables.tf`

```hcl
variable "project_id" {
  type        = string
  description = "Your GCP Project ID"
}

variable "region" {
  type        = string
  default     = "us-west1"
}

variable "zone" {
  type        = string
  default     = "us-west1-a"
}

variable "network_name" {
  type        = string
  default     = "my-custom-mode-network"
}

variable "subnet_name" {
  type        = string
  default     = "my-custom-subnet"
}

variable "subnet_cidr" {
  type        = string
  default     = "10.0.1.0/24"
}

```

### `outputs.tf`

```hcl
output "vm_external_ip" {
  value       = google_compute_instance.default.network_interface[0].access_config[0].nat_ip
  description = "External IP address of the deployed instance."
}

output "vpc_network_id" {
  value       = google_compute_network.vpc_network.id
  description = "The ID of the custom VPC network."
}

```

---

## 🚀 Quick Start Deployment

1. Clone this repository to your local machine or Google Cloud Shell.


2. Initialize the Terraform workspace:
```bash
terraform init

```


3. Preview the infrastructure changes:
```bash
terraform plan -var="project_id=YOUR_GCP_PROJECT_ID"

```


4. Apply the configuration:
```bash
terraform apply -var="project_id=YOUR_GCP_PROJECT_ID" -auto-approve

```



```

```
