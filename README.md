# azure-3tier-secure
Secure 3-Tier Architecture on Azure with Document Intelligence
# Secure 3-Tier Web Application on Azure with Document Intelligence

## Overview
A secure three-tier architecture on Azure using App Service and Azure SQL Database, with Private Endpoint, Managed Identity, and Azure AI Document Intelligence integration.

## Architecture
- **Web Tier**: Azure App Service with VNet Integration
- **Data Tier**: Azure SQL Database with Private Endpoint
- **AI Tier**: Azure AI Document Intelligence
- **Security**: Managed Identity, NSG, Public access disabled on SQL

## Key Design Decisions
- Used Private Endpoint so the database has no public access
- Used Managed Identity instead of SQL username/password
- Stored Document Intelligence Endpoint and Key in App Service Application Settings
- NSG applied on both subnets for additional network control

## Services Used
- Azure App Service
- Azure SQL Database
- Virtual Network + Subnets
- Network Security Group
- Private Endpoint
- Managed Identity
- Azure AI Document Intelligence

## Security Highlights
- Public network access disabled on SQL Server
- Database access only through Private Endpoint
- No hard-coded credentials for SQL (Managed Identity)
- AI service credentials stored as Application Settings
