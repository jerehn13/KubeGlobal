# KubeGlobal – Multi-Region EKS Platform

## Overview
Built a multi-region Kubernetes platform on AWS using EKS, designed for high availability and low latency. The system uses global load balancing and automated failover to keep applications running across regions.

## Features
- Deployed Kubernetes clusters across multiple AWS regions using EKS
- Configured global load balancing with Route 53 and AWS Global Accelerator
- Set up cross-region data replication (e.g., Aurora Global Database)
- Implemented GitOps-based CI/CD with Argo CD and canary deployments
- Built observability with Prometheus, Grafana, and centralized logging

## Technologies
- AWS EKS
- Kubernetes
- Route 53
- AWS Global Accelerator
- Argo CD
- Prometheus & Grafana
- Aurora Global Database

## Impact
- Improved application availability through multi-region failover
- Reduced latency for global users with optimized routing
- Enabled safer deployments using CI/CD and canary releases
- Strengthened monitoring and visibility across distributed systems
