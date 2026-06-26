# Azure Cloud Index

> **Purpose**: Map of Azure services and cloud infrastructure patterns.
> **Last Updated**: 2023-10-27
> **Maintained By**: Owner

## Purpose
To provide a structured approach to mastering Azure cloud services for building and migrating enterprise applications.

## Key Concepts
- **Compute**: App Services, Azure Functions, Azure Container Apps, AKS.
- **Data**: Azure SQL, CosmosDB, Storage Accounts (Blob, Table, Queue).
- **Messaging**: Service Bus, Event Grid, Event Hubs.
- **Identity & Governance**: Entra ID (Azure AD), RBAC, Managed Identities.
- **Networking**: VNETs, Private Links, App Gateway, Front Door.

## Related Technologies
- **Infrastructure as Code**: Azure Bicep, Terraform, ARM Templates.
- **DevOps**: Azure DevOps Pipelines, GitHub Actions.
- **Monitoring**: Azure Monitor, Application Insights, Log Analytics.

## Learning Order
1.  Foundational Services (Identity, Storage, Compute).
2.  Serverless and Managed Containers (Functions, Container Apps).
3.  Advanced Messaging and Integration patterns.
4.  Infrastructure as Code (Bicep) and Automated Deployments.
5.  Advanced Security and Networking (Private Links, VNET Integration).

## Recommended Official Documentation
- [Azure Documentation](https://learn.microsoft.com/en-us/azure/)
- [Microsoft Learn: Azure Paths](https://learn.microsoft.com/en-us/training/azure/)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)

## Notes
- Prefer Managed Identities over connection strings/passwords.
- Use Azure Container Apps for microservices unless Kubernetes-specific features are required.
