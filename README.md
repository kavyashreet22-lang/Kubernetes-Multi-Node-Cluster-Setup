# Kubernetes Multi-Node Cluster Setup

## Project Overview
This project demonstrates how to set up a multi-node Kubernetes cluster on AWS EC2 using kubeadm.

## Architecture
- 1 Master Node (Control Plane)
- 2 Worker Nodes
- Container Runtime: CRI-O
- Network Plugin: Flannel
- Kubernetes Version: v1.29

## Technologies Used
- AWS EC2
- Kubernetes
- kubeadm
- CRI-O
- Flannel
- Nginx

## Implementation Steps
1. Created three EC2 instances on AWS.
2. Configured the Master node.
3. Configured two Worker nodes.
4. Installed Kubernetes components and CRI-O.
5. Initialized the Kubernetes cluster.
6. Installed Flannel for Pod networking.
7. Joined both Worker nodes to the cluster.
8. Deployed Nginx Pods.
9. Verified that Pods were running across both Worker nodes.

## Result
Successfully created a multi-node Kubernetes cluster with one Master node and two Worker nodes. Nginx Pods were automatically scheduled across the two Worker nodes.

## Author
Kubernetes Learning Project
