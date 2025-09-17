# EKS Cluster Setup

This configuration creates an **Amazon EKS** cluster with one managed node group.

## Files
- `cluster-config.yaml` – eksctl configuration file.

## Prerequisites
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) configured with valid credentials  
- [eksctl](https://eksctl.io/) installed (v0.182 or later recommended)  
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed  

## Create the Cluster
```bash
eksctl create cluster -f cluster-config.yaml
