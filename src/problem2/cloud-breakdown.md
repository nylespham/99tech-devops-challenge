# High-level View:

<img src="./AWS Holistic View.png">

## List of services used:

- AWS API Gateway
- Route53
- WAF
- Auto Scaling Group
- Fargate
- Amazon Elasitc Cache
- AWS Cloud HSM
- EKS
- EC2
- RDS Aurora
- Amazon Managed Prometheus and Grafana
- Cross-account shared Transit Gateway
- NLB/ALB
- S3 Hosted Website Enabled
- AWS Organizations
- AWS SSO
- ECR
- Secrets Manager

## Breakdown

* In AWS account dmz:
    - Web static content will be powered by CDN + WAF + S3
    - Application API will be exposed by AWS API Gateway with ELB as backend
    - We implement DR strategy by having 2 clusters active-passive to host the Kong Gateway
    - In Kubernetes, Ingress will have its backend as the external name of hosted zones in applications accounts

* In AWS account applications:
    - Application workloads run on EKS clusters with Auto Scaling Groups for worker nodes
    - Fargate is used for serverless container execution for specific workloads, in this case for Karpenter Controller
    - RDS Aurora provides managed database services with multi-AZ deployment
    - Amazon ElastiCache handles caching layer for improved performance
    - Application Load Balancers (ALB) distribute traffic to application services
    - Secrets Manager stores application credentials and sensitive configuration
    - Services connect to dmz account via Transit Gateway for external traffic routing
    - AWS Cloud HSM provides hardware security modules for cryptographic operations

* In AWS account monitoring:
    - Amazon Managed Prometheus collects and stores metrics from all accounts
    - Amazon Managed Grafana provides visualization and dashboards for observability
    - Centralized logging and monitoring for cross-account infrastructure
    - Alerting and notification systems for operational insights

* In AWS account master:
    - AWS Organizations manages the multi-account structure and policies
    - AWS SSO provides centralized identity and access management
    - Service Control Policies (SCPs) enforce governance across all accounts
    - Consolidated billing and cost management
    - Cross-account IAM roles and trust relationships

* In AWS account platform shared:
    - Transit Gateway enables network connectivity between all accounts
    - Shared VPC resources and networking infrastructure
    - Centralized security services and compliance tools
    - Shared services like DNS (Route53 hosted zones) for internal resolution
    - EKS cluster to host platform tools such as Gitlab, etc.
    - Network Load Balancers (NLB) for TCP/UDP traffic distribution
    - Common infrastructure components used across multiple accounts
    - ECR act as a central container images registry for application deployments, tools