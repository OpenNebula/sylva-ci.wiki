# Introduction

This repository contains all the necessary configuration for running the Sylva Continuous Integration workflow with [Sylva Project](https://gitlab.com/sylva-projects/sylva) and [OpenNebula Cluster API Provider (CAPONE)](https://github.com/OpenNebula/cluster-api-provider-opennebula).

# Requirements

| Dependency             | Version                  |
| ---------------------- | ------------------------ |
| OpenNebula             | >= 6.10                  |
| Terraform              | >= 1.18                  |


# Components

- Nix: A purely functional package manager for enhancing reproducibility of system configurations. More information in the [official documentation](https://nixos.org/guides/how-nix-works/).
- NixOS: An operative system based on Nix package manager. It allows to declaratively configure all the operative system configuration. More information in the [official documentation](https://nixos.org/guides/how-nix-works/).
- Asynq: Simple, reliable, and efficient distributed task queue in Go [official repository](https://github.com/hibiken/asynq).
- Asynqmon: Web UI for Asynq task queue [official repository](https://github.com/hibiken/asynqmon).
- Redis: An in-memory key–value database, used as a distributed cache and message broker, with optional durability [official repository](https://github.com/redis/redis).
- Sylva units Helm chart: Defines the piece of software and configuration elements for the deployed Sylva stack. More info on the respective [Sylva project documentation](https://gitlab.com/mopala/sylva-core/-/tree/capone/charts/sylva-units).
- CAPONE: The OpenNebula Cluster API Provider. Allows to provision OpenNebula infrastructure for Kubernetes Cluster deployed through the Kubernetes Cluster API. It's deployed through the Sylva units Helm chart. More information
on the [CAPONE repo wiki](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki).

# Deployment

We're using NIX flakes and Asynq for configuring and running the workflow. For that purpose, we will need a Nix compatible Operating System, so we've included a Terraform script to automatically
create a Virtual Machine through OpenNebula from a NixOS image. First, you should create an `terraform.auto.tfvars` file from the [`terraform.auto.tfvars.sample`](../blob/master/terraform.auto.tfvars.sample)
sample file and modify it properly to point to the OpenNebula API endpoint.

Now you can execute the terraform `main.tf` file directly with Terraform or using the provided Makefile:
```
make apply
```

The virtual machine will be created and the [`setup-sylva-ci.sh`](../blob/master/setup-sylva-ci.sh) script will be run as VM user data. This bash script basically configures the VM with Cloud-init,
builds installs the sylva-ci (Asynq-based application), enables docker registry, then configures the systemd timers All those configurations are done throug Nix flakes.

Once the user data script is executed, the VM is ready to host the CI workflow job execution periodically. The Asynqmon UI is configured by default to bind on `:3000`.
