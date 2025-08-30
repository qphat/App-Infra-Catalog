# AWS Service Catalog Portfolio

A comprehensive AWS CloudFormation solution for creating a Service Catalog portfolio with Network and Application products for development teams.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## 🎯 Overview

This project provides a complete AWS Service Catalog implementation with:

- **Service Catalog Portfolio**: Centralized management for development teams
- **Network Infrastructure**: Multi-AZ VPC with public/private subnets
- **Application Stack**: Web application with Aurora database
- **Security Groups**: Proper network segmentation
- **IAM Roles**: Least privilege access control

## 🏗️ Architecture

![AWS Architecture Diagram](images/diagram.png)

### Architecture Flow

1. **Service Catalog** manages Network and App products
2. **Network Stack** creates VPC with multi-AZ subnets
3. **Application Stack** deploys web app with database
4. **Security Groups** control traffic between components
5. **IAM Roles** provide secure access permissions

## 📁 Project Structure

```
aws-catalog/
├── awsCatalog/
│   └── service-catalog-portfolio.yaml    # Service Catalog portfolio
└── teamplate/
    ├── network-prod.yaml                 # Network infrastructure
    └── appstack.yaml                     # Application stack
```

### Template Descriptions

| Template | Purpose | Key Components |
|----------|---------|----------------|
| `service-catalog-portfolio.yaml` | Service Catalog management | Portfolio, Products, Associations |
| `network-prod.yaml` | Network infrastructure | VPC, Subnets, Security Groups |
| `appstack.yaml` | Application deployment | EC2, Aurora, Load Balancer |

## ✅ Prerequisites

Before deploying, ensure you have:

- [ ] AWS CLI installed and configured
- [ ] Appropriate AWS permissions for:
  - Service Catalog
  - CloudFormation
  - EC2, VPC, RDS, IAM
- [ ] S3 bucket for template storage
- [ ] Understanding of AWS networking concepts

## 🚀 Quick Start

### 1. Prepare S3 Bucket

```bash
# Create S3 bucket for templates
aws s3 mb s3://your-service-catalog-bucket

# Upload templates
aws s3 cp teamplate/network-prod.yaml s3://your-service-catalog-bucket/
aws s3 cp teamplate/appstack.yaml s3://your-service-catalog-bucket/
```

### 2. Update Configuration

Edit `awsCatalog/service-catalog-portfolio.yaml`:
```yaml
LoadTemplateFromURL: https://s3.amazonaws.com/YOUR-BUCKET-NAME/network-prod.yaml
LoadTemplateFromURL: https://s3.amazonaws.com/YOUR-BUCKET-NAME/appstack.yaml
```

### 3. Deploy Infrastructure

```bash
# Deploy Service Catalog Portfolio
aws cloudformation create-stack \
  --stack-name dev-team-portfolio \
  --template-body file://awsCatalog/service-catalog-portfolio.yaml \
  --capabilities CAPABILITY_IAM

# Deploy Network Infrastructure
aws cloudformation create-stack \
  --stack-name network-infrastructure \
  --template-body file://teamplate/network-prod.yaml \
  --parameters ParameterKey=VpcCIDR,ParameterValue=10.60.0.0/16

# Deploy Application Stack
aws cloudformation create-stack \
  --stack-name application-stack \
  --template-body file://teamplate/appstack.yaml \
  --parameters ParameterKey=NetworkStackName,ParameterValue=network-infrastructure
```

### 4. Verify Deployment

```bash
# Check stack status
aws cloudformation describe-stacks --stack-name dev-team-portfolio
aws cloudformation describe-stacks --stack-name network-infrastructure
aws cloudformation describe-stacks --stack-name application-stack
```

## ⚙️ Configuration

### Network Template Parameters

| Parameter | Description | Default | Required |
|-----------|-------------|---------|----------|
| `VpcCIDR` | VPC CIDR block | `10.60.0.0/16` | No |
| `PublicSubnet1CIDR` | Public subnet 1 | `10.60.0.0/24` | No |
| `PublicSubnet2CIDR` | Public subnet 2 | `10.60.1.0/24` | No |
| `PrivateSubnet1CIDR` | Private subnet 1 | `10.60.3.0/24` | No |
| `PrivateSubnet2CIDR` | Private subnet 2 | `10.60.4.0/24` | No |
| `SourceCidr` | Security group source | `0.0.0.0/0` | No |

### Application Template Parameters

| Parameter | Description | Default | Required |
|-----------|-------------|---------|----------|
| `NetworkStackName` | Network stack name | - | **Yes** |
| `MasterUserName` | Database username | `Admin` | No |
| `MasterPassword` | Database password | `password1234!` | No |

## 🔒 Security

### Security Groups

| Security Group | Purpose | Inbound Rules |
|----------------|---------|---------------|
| **Load Balancer SG** | ALB access | All traffic from internet |
| **EC2 Instance SG** | Application server | HTTP/HTTPS from ALB |
| **Database SG** | Aurora access | MySQL from EC2 instances |

### IAM Permissions

- **EC2 Instance Role**: S3 read access, RDS describe access
- **Service Catalog**: Portfolio and product management
- **CloudFormation**: Stack deployment and management

### Best Practices

- ✅ Use private subnets for sensitive resources
- ✅ Implement least privilege access
- ✅ Enable VPC flow logs for monitoring
- ✅ Use AWS Secrets Manager for production credentials
- ✅ Regular security group reviews

## 🐛 Troubleshooting

### Common Issues

#### Template Validation Errors
```bash
# Validate templates
aws cloudformation validate-template --template-body file://teamplate/network-prod.yaml
aws cloudformation validate-template --template-body file://teamplate/appstack.yaml
aws cloudformation validate-template --template-body file://awsCatalog/service-catalog-portfolio.yaml
```

#### Stack Creation Failures

| Error | Solution |
|-------|----------|
| `Template URL not found` | Verify S3 bucket and file paths |
| `Security group not found` | Deploy network stack first |
| `IAM permission denied` | Add `CAPABILITY_IAM` flag |
| `Subnet not found` | Check network stack name parameter |

#### Application Issues

```bash
# Check EC2 instance status
aws ec2 describe-instances --filters "Name=tag:Name,Values=AppServer"

# Check Aurora cluster status
aws rds describe-db-clusters --db-cluster-identifier your-cluster-name

# Check load balancer health
aws elbv2 describe-target-health --target-group-arn your-target-group-arn
```

### Debug Commands

```bash
# View stack events
aws cloudformation describe-stack-events --stack-name your-stack-name

# Check exports
aws cloudformation list-exports

# Validate template syntax
python -c "import yaml; yaml.safe_load(open('template.yaml', 'r'))"
```

## 📊 Monitoring & Maintenance

### CloudWatch Metrics

- EC2 instance metrics (CPU, memory, network)
- Aurora database metrics
- Load balancer metrics
- VPC flow logs

### Cost Optimization

- Use NAT Instance instead of NAT Gateway for dev/test
- Implement auto-scaling for EC2 instances
- Monitor Aurora serverless scaling
- Regular resource cleanup

### Updates

```bash
# Update stack with new template
aws cloudformation update-stack \
  --stack-name your-stack-name \
  --template-body file://updated-template.yaml

# Update Service Catalog product
aws servicecatalog update-product \
  --id your-product-id \
  --provisioning-artifact-parameters file://new-version.json
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow AWS CloudFormation best practices
- Add proper error handling and validation
- Include comprehensive documentation
- Test templates in non-production environment
- Use semantic versioning for releases

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For issues and questions:

- Create an issue in the repository
- Check the troubleshooting section
- Review AWS CloudFormation documentation
- Consult AWS Service Catalog best practices

---

**Note**: This is a production-ready template. For production deployments, consider implementing additional security measures, monitoring, and backup strategies.
