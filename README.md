# Google Kubernetes Engine (GKE) Cluster Terraform module

This module deploys a Kubernetes cluster on Google Cloud Platform (GCP) using the Google Kubernetes Engine (GKE) service. The GKE cluster is provisioned with a single node pool, and it comes with a generated Kubernetes certs credentials.

## Usage

```terraform
provider "google" {
  # Configuration options
  project = var.GOOGLE_PROJECT
  region  = var.GOOGLE_REGION
}

resource "google_container_cluster" "this" {
  name     = var.GKE_CLUSTER_NAME
  location = var.GOOGLE_REGION

  initial_node_count       = 1
  remove_default_node_pool = true
}

resource "google_container_node_pool" "this" {
  name       = var.GKE_POOL_NAME
  project    = google_container_cluster.this.project
  cluster    = google_container_cluster.this.name
  location   = google_container_cluster.this.location
  node_count = var.GKE_NUM_NODES

  node_config {
    machine_type = var.GKE_MACHINE_TYPE
  }
}

module "gke_auth" {
  depends_on = [
    google_container_cluster.this
  ]
  source               = "terraform-google-modules/kubernetes-engine/google//modules/auth"
  version              = ">= 24.0.0"
  project_id           = var.GOOGLE_PROJECT
  cluster_name         = google_container_cluster.this.name
  location             = var.GOOGLE_REGION
}

resource "local_file" "kubeconfig" {
  content  = module.gke_auth.kubeconfig_raw
  filename = "${path.module}/kubeconfig"
}

output "kubeconfig" {
  value = "${path.module}/kubeconfig"
}
```

## Inputs

|       Name       |            Description           |  Type  |     Default     | Required |
|:----------------:|:--------------------------------:|:------:|:---------------:|:--------:|
| GOOGLE_PROJECT   | GCP project name                 | string | no              |    no    |
| GOOGLE_REGION    | GCP region name                  | string | "us-central1-c" |    no    |
| GKE_MACHINE_TYPE | GKE node machine type            | string | "g1-small"      |    no    |
| GKE_NUM_NODES    | Number of nodes in the node pool | number | 2               |    no    |

## Outputs
kubeconfig - Generated Kubernetes configuration file

## Cost Estimation

### Overview

This module uses [Infracost](https://www.infracost.io/) to estimate infrastructure costs. Infracost is a cost estimation tool for cloud infrastructure that helps developers and DevOps teams better understand and manage costs associated with cloud infrastructure.

### Installation

Install Infracost using the following command:

```bash
curl -fsSL https://raw.githubusercontent.com/infracost/infracost/master/scripts/install.sh | sh
```

After installation, authenticate with Infracost:

```bash
infracost auth login
```

### Usage

To estimate costs for this Terraform configuration, run:

```bash
infracost breakdown --path=.
```

### Cost Examples

The following table shows estimated monthly costs for different configurations:

| Configuration | Machine Type | Nodes | Storage (GB) | Monthly Cost |
|:-------------:|:------------:|:-----:|:------------:|:------------:|
| Basic         | g1-small     | 2     | 200          | ~$107        |
| Standard      | g1-small     | 3     | 300          | ~$124        |
| Medium        | g1-small     | 5     | 500          | ~$159        |
| High          | c3-standard-4| 2    | 200          | ~$386        |
| Maximum       | c3-standard-4| 4    | 400          | ~$699        |

**Note:** These are baseline cost estimates. Actual costs may vary based on usage patterns, discounts, and other factors.

### Cost Breakdown

The cost estimation includes the following components:

1. **Instance Usage**: Cost for running compute instances (nodes) based on machine type and number of nodes
   - Example: `g1-small` instances at ~$0.018/hour per instance
   - Example: `c3-standard-4` instances at ~$0.209/hour per instance

2. **Storage**: Cost for persistent disk storage (pd-standard)
   - Standard provisioned storage: ~$0.04/GB per month

3. **Cluster Management Fee**: Fixed fee for GKE cluster management
   - Cluster management fee: $0.10/hour (~$73/month)

To get more accurate usage-based cost estimates, configure Infracost Cloud settings as described in the [Infracost documentation](https://www.infracost.io/docs/).

## Requirements
This module requires Terraform 0.12 or later, and the following provider:

hashicorp/google 4.52.0

## License
This module is licensed under the MIT License. See the LICENSE file for details.
