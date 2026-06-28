# Financial Transaction Processing Engine - Architecture Blueprint

## 1. THE LOGICAL DATA HIGHWAY

```mermaid
flowchart LR
    subgraph EDGE_NETWORK["🌐 EDGE NETWORK | Global Accelerator Layer"]
        direction TB
        GA[("🌍 AWS Global Accelerator")]
        CF[("☁️ CloudFront CDN")]
        WAF[("🛡️ AWS WAF v2")]
        
        GA -->|Anycast IP / TLS 1.3| CF
        CF -->|HTTPS/443 + JWT Validation| WAF
    end

    subgraph DMZ_PUBLIC["🚧 PUBLIC DMZ | API Ingestion Zone"]
        direction TB
        ALB[("⚖️ Application Load Balancer"])
        APIGW[("🔌 Amazon API Gateway WebSocket/REST")]
        RATE_LIMIT[("⏱️ Rate Limiter 50K RPS")]
        
        WAF -->|HTTPS/mTLS| ALB
        ALB -->|HTTP/2 gRPC| APIGW
        APIGW -->|Throttle Check| RATE_LIMIT
    end

    subgraph COMPUTE_PRIVATE["🔒 PRIVATE SUBNET | Compute & Fraud Detection"]
        direction TB
        subgraph FRAUD_CLUSTER["Fraud Detection Microservices"]
            direction LR
            FD1[("🎯 Fraud Service Pod-1"]]
            FD2[("🎯 Fraud Service Pod-2"]]
            FD3[("🎯 Fraud Service Pod-3"]]
        end
        
        EKS[("☸️ Amazon EKS Cluster")]
        SVC_MESH[("🕸️ App Mesh Service Grid")]
        CACHE[("⚡ ElastiCache Redis Cluster")]
        
        RATE_LIMIT -->|gRPC/TLS 1.3| EKS
        EKS -->|CNI Isolation| SVC_MESH
        SVC_MESH -->|Async gRPC| FD1 & FD2 & FD3
        FD1 & FD2 & FD3 -->|Read-Through| CACHE
    end

    subgraph DATA_ISOLATED["🗄️ ISOLATED DATA TIER | ACID Storage"]
        direction TB
        AURORA[("📊 Aurora Global Database")]
        AURORA_WRITER[("✍️ Writer Instance us-east-1")]
        AURORA_READER1[("📖 Reader Instance eu-west-1")]
        AURORA_READER2[("📖 Reader Instance ap-northeast-1")]
        
        DYNAMO[("🔥 DynamoDB Global Tables")]
        
        AURORA_WRITER <-->|MySQL Protocol TLS| AURORA_READER1
        AURORA_WRITER <-->|MySQL Protocol TLS| AURORA_READER2
        FD1 & FD2 & FD3 -->|JDBC SSL| AURORA_WRITER
        FD1 & FD2 & FD3 -->|DynamoDB API TLS| DYNAMO
    end

    subgraph ANALYTICS_OFFLOAD["❄️ COLD STORAGE | Compliance Data Lake"]
        direction TB
        KINESIS[("🌊 Kinesis Data Firehose")]
        GLUE[("🔧 AWS Glue ETL")]
        S3_COLD[("🧊 S3 Glacier Deep Archive")]
        ATHENA[("📊 Amazon Athena")]
        
        DYNAMO -->|Stream Records| KINESIS
        AURORA_WRITER -->|Binlog Replication| KINESIS
        KINESIS -->|Batch Put| GLUE
        GLUE -->|Parquet/ORC| S3_COLD
        S3_COLD -->|Federated Query| ATHENA
    end

    subgraph OBSERVABILITY["👁️ OBSERVABILITY | Cross-Cutting Concerns"]
        direction TB
        CW[("📈 CloudWatch Metrics")]
        XRAY[("🔍 AWS X-Ray")]
        DLQ[("📫 SQS Dead Letter Queue")]
        
        FD1 & FD2 & FD3 -.->|Metrics Stream| CW
        SVC_MESH -.->|Trace Spans| XRAY
        FD1 & FD2 & FD3 -.->|Error Events| DLQ
    end

    style EDGE_NETWORK fill:#1a1a2e,stroke:#0f3460,color:#fff
    style DMZ_PUBLIC fill:#16213e,stroke:#0f3460,color:#fff
    style COMPUTE_PRIVATE fill:#0f3460,stroke:#16213e,color:#fff
    style DATA_ISOLATED fill:#1a1a2e,stroke:#e94560,color:#fff
    style ANALYTICS_OFFLOAD fill:#16213e,stroke:#533483,color:#fff
    style OBSERVABILITY fill:#0f3460,stroke:#f39c12,color:#fff
```

---

## 2. THE RESILIENCY & INFRASTRUCTURE MATRIX

| Cloud Component | AWS Native Service | Multi-AZ/Region HA Strategy | Hard Security/Encryption Guardrail |
|-----------------|-------------------|----------------------------|------------------------------------|
| **Global Traffic** | AWS Global Accelerator | Active-Active across 3 regions with health-based routing | Static Anycast IPs, DDoS Shield Advanced, TLS 1.3 enforced |
| **API Gateway** | Amazon API Gateway + ALB | Regional deployment with cross-region failover via Route53 | mTLS client certs, JWT/OIDC validation, WAF SQLi/XSS rules |
| **Compute Layer** | Amazon EKS with Fargate | 3 AZ spread, Cluster Autoscaler, Karpenter for spot diversity | Pod Identity IRSA, Network Policies, Seccomp profiles |
| **Fraud Detection** | Lambda@Edge + EKS Pods | Edge compute at 50+ PoPs, EKS multi-AZ pod distribution | Code signing, immutable containers, memory encryption |
| **Caching Tier** | ElastiCache Redis Global Datastore | Primary us-east-1, replicas in eu-west-1 & ap-northeast-1 | Encryption at-rest AES-256, in-transit TLS, AUTH tokens |
| **Primary Database** | Aurora Global Database | 1 writer region, 5 read-only cross-region replicas <1s lag | IAM DB auth, encryption keys per region, backup retention 35d |
| **Session Store** | DynamoDB Global Tables | 3-region replication with conflict resolution | Point-in-time recovery, customer-managed KMS keys |
| **Event Streaming** | Kinesis Data Firehose | Multi-AZ shards, automatic scaling to 50K records/sec | Server-side encryption, VPC endpoint only, no public access |
| **Data Lake** | S3 + Glacier Deep Archive | Cross-region replication (CRR) to disaster recovery region | Object lock compliance mode, bucket policies deny non-SSL |
| **Message Queue** | Amazon SQS FIFO + DLQ | 3 AZ redundancy, message deduplication, 14-day retention | SSE-SQS encryption, IAM policy least privilege, VPC endpoints |
| **Secrets Mgmt** | AWS Secrets Manager | Automatic rotation every 24h, cross-region replica secrets | Resource policies, CloudTrail logging, no plaintext exports |
| **Monitoring** | CloudWatch + X-Ray | Metric streams to secondary region, composite alarms | Encryption of logs, VPC flow log analysis, anomaly detection |

---

## 3. THE COMPONENT DEPENDENCY TREE

```mermaid
classDiagram
    class GlobalAccelerator {
        +AnycastIP[] ipRanges
        +EndpointGroup[] groups
        +HealthCheckProtocol protocol
        +failover() bool
    }

    class APIGateway {
        +String restApiId
        +WebSocketRoute[] routes
        +UsagePlan throttling
        +validateRequest() HttpRequest
    }

    class EKSCluster {
        +String clusterName
        +NodeGroup[] nodeGroups
        +Addon[] addons
        +scaleReplicas(int) void
    }

    class FraudDetectionService {
        -RedisClient cache
        -AuroraConnection db
        -KinesisProducer stream
        +detectFraud(Transaction) Decision
        +cacheResult(string, Decision) void
    }

    class AuroraGlobalDB {
        +String globalClusterId
        +DBCluster[] members
        +int replicationLagMs
        +commitTransaction(Transaction) bool
    }

    class DynamoDBGlobal {
        +String tableName
        +GlobalSecondaryIndex[] gsi
        +TimeToLive ttl
        +putItem(Item) void
    }

    class KinesisFirehose {
        +String deliveryStreamId
        +S3DestinationConfig s3Config
        +DataTransformation transform
        +putRecordBatch(Records) void
    }

    class SQS_DLQ {
        +String queueUrl
        +int maxReceiveCount
        +int visibilityTimeout
        +sendMessage(Message) void
    }

    class ElastiCacheRedis {
        +String cacheClusterId
        +CacheNode[] nodes
        +int port
        +get(string) string
        +set(string, string) void
    }

    GlobalAccelerator "1" --> "3..*" APIGateway : routes/to
    APIGateway "1" --> "1" EKSCluster : invokes/via-gRPC
    EKSCluster "1" *-- "3..*" FraudDetectionService : deploys/pods
    FraudDetectionService "1" --> "1" ElastiCacheRedis : reads/writes/cache
    FraudDetectionService "1" --> "1" AuroraGlobalDB : commits/ACID
    FraudDetectionService "1" --> "1" DynamoDBGlobal : stores/session-state
    FraudDetectionService "1" --> "1" KinesisFirehose : streams/events
    FraudDetectionService "1" --> "1" SQS_DLQ : errors/to-DLQ
    AuroraGlobalDB "1" --> "5" DBClusterMember : replicates/to-regions
    DynamoDBGlobal "1" --> "3" ReplicaTable : syncs/cross-region
    KinesisFirehose "1" --> "1" S3Glacier : delivers/to-cold-storage

    note for FraudDetectionService "Stateless microservice\nContainerized on EKS\nAuto-scales 50K RPS"
    note for AuroraGlobalDB "Cross-region replication\n<1s RPO, RTO < 60s\nACID compliant"
    note for SQS_DLQ "Dead Letter Queue\nMax receives: 5\nRetention: 14 days"

    class DBClusterMember {
        +String dbClusterIdentifier
        +String availabilityZone
        +string status
    }

    class ReplicaTable {
        +String region
        +ProvisionedThroughput throughput
        +bool inSync
    }

    class S3Glacier {
        +String bucketName
        +StorageClass storageClass
        +ObjectLock enabled
    }
```

---

## 4. THE "ONE-CLICK" PROVISIONING BLUEPRINT

```hcl
# =============================================================================
# FINANCIAL TRANSACTION PROCESSING ENGINE - TERRAFORM MODULE
# Production-Grade, Multi-Region, Zero-Trust Architecture
# =============================================================================

terraform {
  required_version = ">= 1.7.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.30"
    }
  }
  
  backend "s3" {
    bucket         = "tfstate-financial-engine-prod"
    key            = "financial-transaction-engine/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "tfstate-locks"
  }
}

# -----------------------------------------------------------------------------
# VARIABLES
# -----------------------------------------------------------------------------

variable "environment" {
  type        = string
  description = "Environment name (prod/staging/dev)"
  validation {
    condition     = var.environment == "prod"
    error_message = "Only production environment is supported for this module."
  }
}

variable "regions" {
  type        = list(string)
  description = "List of AWS regions for global deployment"
  default     = ["us-east-1", "eu-west-1", "ap-northeast-1"]
}

variable "vpc_cidr" {
  type        = string
  description = "CIDR block for VPC"
  default     = "10.0.0.0/16"
}

variable "fraud_detection_cpu" {
  type        = number
  description = "CPU units for fraud detection pods"
  default     = 1024
}

variable "fraud_detection_memory" {
  type        = number
  description = "Memory in MiB for fraud detection pods"
  default     = 2048
}

variable "min_fraud_pods" {
  type        = number
  description = "Minimum number of fraud detection pods"
  default     = 10
}

variable "max_fraud_pods" {
  type        = number
  description = "Maximum number of fraud detection pods (auto-scale)"
  default     = 500
}

variable "target_requests_per_second" {
  type        = number
  description = "Target RPS for HPA scaling"
  default     = 50000
}

# -----------------------------------------------------------------------------
# LOCALS
# -----------------------------------------------------------------------------

locals {
  common_tags = {
    Environment = var.environment
    Project     = "FinancialTransactionEngine"
    CostCenter  = "CC-FIN-001"
    Compliance  = "SOC2-PCI-DSS"
    ManagedBy   = "Terraform"
  }
  
  private_subnets = [
    cidrsubnet(var.vpc_cidr, 8, 1),
    cidrsubnet(var.vpc_cidr, 8, 2),
    cidrsubnet(var.vpc_cidr, 8, 3)
  ]
  
  public_subnets = [
    cidrsubnet(var.vpc_cidr, 8, 10),
    cidrsubnet(var.vpc_cidr, 8, 11),
    cidrsubnet(var.vpc_cidr, 8, 12)
  ]
}

# -----------------------------------------------------------------------------
# PROVIDER CONFIGURATION
# -----------------------------------------------------------------------------

provider "aws" {
  region = var.regions[0]
  
  default_tags {
    tags = local.common_tags
  }
}

provider "aws" {
  alias  = "region_eu"
  region = var.regions[1]
  
  default_tags {
    tags = local.common_tags
  }
}

provider "aws" {
  alias  = "region_ap"
  region = var.regions[2]
  
  default_tags {
    tags = local.common_tags
  }
}

# -----------------------------------------------------------------------------
# VPC & NETWORKING (PRIMARY REGION)
# -----------------------------------------------------------------------------

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = "${var.environment}-financial-engine-vpc"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "${var.environment}-igw"
  }
}

resource "aws_subnet" "private" {
  count             = length(local.private_subnets)
  vpc_id            = aws_vpc.main.id
  cidr_block        = local.private_subnets[count.index]
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  tags = {
    Name = "${var.environment}-private-subnet-${count.index + 1}"
    Type = "Private"
  }
}

resource "aws_subnet" "public" {
  count             = length(local.public_subnets)
  vpc_id            = aws_vpc.main.id
  cidr_block        = local.public_subnets[count.index]
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  map_public_ip_on_launch = false
  
  tags = {
    Name = "${var.environment}-public-subnet-${count.index + 1}"
    Type = "Public"
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}

# -----------------------------------------------------------------------------
# SECURITY GROUPS - ZERO TRUST MODEL
# -----------------------------------------------------------------------------

resource "aws_security_group" "eks_nodes" {
  name        = "${var.environment}-eks-node-sg"
  description = "Security group for EKS worker nodes"
  vpc_id      = aws_vpc.main.id
  
  # Deny all ingress by default - explicit allow only
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
    description = "Allow all outbound traffic"
  }
  
  tags = local.common_tags
}

resource "aws_security_group_rule" "eks_node_inbound_from_eks_control_plane" {
  security_group_id = aws_security_group.eks_nodes.id
  type              = "ingress"
  from_port         = 1025
  to_port           = 65535
  protocol          = "tcp"
  cidr_blocks       = [var.vpc_cidr]
  description       = "Allow inbound from EKS control plane and pods"
}

resource "aws_security_group_rule" "eks_node_inbound_redis" {
  security_group_id = aws_security_group.eks_nodes.id
  type              = "ingress"
  from_port         = 6379
  to_port           = 6379
  protocol          = "tcp"
  cidr_blocks       = [var.vpc_cidr]
  description       = "Allow Redis connections within VPC"
}

resource "aws_security_group" "aurora" {
  name        = "${var.environment}-aurora-sg"
  description = "Security group for Aurora Global Database"
  vpc_id      = aws_vpc.main.id
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
    description = "Allow all outbound"
  }
  
  tags = local.common_tags
}

resource "aws_security_group_rule" "aurora_mysql_ingress" {
  security_group_id = aws_security_group.aurora.id
  type              = "ingress"
  from_port         = 3306
  to_port           = 3306
  protocol          = "tcp"
  cidr_blocks       = [var.vpc_cidr]
  description       = "MySQL/Aurora connections from VPC only"
}

resource "aws_security_group" "elasticache_redis" {
  name        = "${var.environment}-redis-sg"
  description = "Security group for ElastiCache Redis"
  vpc_id      = aws_vpc.main.id
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
    description = "Allow all outbound"
  }
  
  tags = local.common_tags
}

resource "aws_security_group_rule" "redis_ingress" {
  security_group_id = aws_security_group.elasticache_redis.id
  type              = "ingress"
  from_port         = 6379
  to_port           = 6379
  protocol          = "tcp"
  cidr_blocks       = [var.vpc_cidr]
  description       = "Redis connections from EKS pods only"
}

# -----------------------------------------------------------------------------
# EKS CLUSTER FOR FRAUD DETECTION
# -----------------------------------------------------------------------------

resource "aws_eks_cluster" "fraud_detection" {
  name     = "${var.environment}-fraud-detection-cluster"
  role_arn = aws_iam_role.eks_cluster.arn
  version  = "1.28"
  
  vpc_config {
    subnet_ids              = aws_subnet.private[*].id
    endpoint_private_access = true
    endpoint_public_access  = false
    security_group_ids      = [aws_security_group.eks_nodes.id]
  }
  
  encryption_config {
    provider {
      key_arn = aws_kms_key.eks_secrets.arn
    }
    resources = ["secrets"]
  }
  
  enabled_cluster_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]
  
  lifecycle {
    ignore_changes = [
      vpc_config[0].security_group_ids
    ]
  }
  
  tags = local.common_tags
}

resource "aws_eks_node_group" "fraud_nodes" {
  cluster_name    = aws_eks_cluster.fraud_detection.name
  node_group_name = "${var.environment}-fraud-node-group"
  node_role_arn   = aws_iam_role.eks_nodes.arn
  subnet_ids      = aws_subnet.private[*].id
  
  instance_types = ["m6i.2xlarge", "m6i.4xlarge"]
  
  scaling_config {
    desired_size = 20
    max_size     = 100
    min_size     = 5
  }
  
  update_config {
    max_unavailable_percentage = 25
  }
  
  launch_template {
    id      = aws_launch_template.eks_nodes.id
    version = "$Latest"
  }
  
  lifecycle {
    ignore_changes = [
      scaling_config[0].desired_size
    ]
  }
  
  tags = merge(local.common_tags, {
    "kubernetes.io/cluster/${aws_eks_cluster.fraud_detection.name}" = "owned"
  })
}

resource "aws_launch_template" "eks_nodes" {
  name_prefix   = "${var.environment}-eks-node-"
  image_id      = data.aws_ssm_parameter.eks_ami.value
  instance_type = "m6i.2xlarge"
  
  iam_instance_profile {
    arn = aws_iam_instance_profile.eks_nodes.arn
  }
  
  network_interfaces {
    associate_public_ip_address = false
    security_groups             = [aws_security_group.eks_nodes.id]
  }
  
  block_device_mappings {
    device_name = "/dev/xvda"
    
    ebs {
      volume_size           = 100
      volume_type           = "gp3"
      encrypted             = true
      kms_key_id            = aws_kms_key.ebs_encryption.arn
      delete_on_termination = true
    }
  }
  
  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }
  
  tag_specifications {
    resource_type = "instance"
    tags          = local.common_tags
  }
  
  tag_specifications {
    resource_type = "volume"
    tags          = local.common_tags
  }
}

data "aws_ssm_parameter" "eks_ami" {
  name = "/aws/service/eks/optimized-ami/1.28/amazon-linux-2/recommended/image_id"
}

# -----------------------------------------------------------------------------
# AURORA GLOBAL DATABASE
# -----------------------------------------------------------------------------

resource "aws_rds_global_cluster" "financial_global" {
  global_cluster_identifier = "${var.environment}-financial-global-db"
  engine                    = "aurora-mysql"
  engine_version            = "8.0.mysql_aurora.3.04.0"
  database_name             = "financial_transactions"
  storage_encrypted         = true
  
  deletion_protection = true
}

resource "aws_rds_cluster" "aurora_primary" {
  provider = aws
  
  cluster_identifier     = "${var.environment}-aurora-primary"
  global_cluster_identifier = aws_rds_global_cluster.financial_global.id
  engine                 = "aurora-mysql"
  engine_version         = "8.0.mysql_aurora.3.04.0"
  database_name          = "financial_transactions"
  master_username        = "fin_admin"
  master_password        = random_password.aurora_password.result
  port                   = 3306
  
  db_subnet_group_name   = aws_db_subnet_group.aurora.name
  vpc_security_group_ids = [aws_security_group.aurora.id]
  
  storage_encrypted      = true
  kms_key_id            = aws_kms_key.aurora_encryption.arn
  
  backup_retention_period = 35
  preferred_backup_window = "02:00-04:00"
  skip_final_snapshot   = false
  final_snapshot_identifier = "${var.environment}-final-aurora-snapshot"
  
  serverlessv2_scaling_configuration {
    min_capacity = 2.0
    max_capacity = 128.0
  }
  
  enabled_cloudwatch_logs_exports = ["audit", "error", "general", "slowquery"]
  
  tags = local.common_tags
}

resource "aws_rds_cluster_instance" "aurora_instances" {
  count = 3
  
  identifier         = "${var.environment}-aurora-writer-${count.index}"
  cluster_identifier = aws_rds_cluster.aurora_primary.id
  instance_class     = "db.r6g.4xlarge"
  engine             = aws_rds_cluster.aurora_primary.engine
  engine_version     = aws_rds_cluster.aurora_primary.engine_version
  
  publicly_accessible = false
  performance_insights_enabled = true
  
  tags = local.common_tags
}

resource "aws_db_subnet_group" "aurora" {
  name       = "${var.environment}-aurora-subnet-group"
  subnet_ids = aws_subnet.private[*].id
  
  tags = local.common_tags
}

# -----------------------------------------------------------------------------
# ELASTICACHE REDIS GLOBAL DATASTORE
# -----------------------------------------------------------------------------

resource "aws_elasticache_global_replication_group" "redis_global" {
  global_replication_group_id_suffix = "financial-redis-global"
  primary_replication_group_id       = aws_elasticache_replication_group.redis_primary.id
  automatic_failover_enabled         = true
  engine_version                     = "7.0"
}

resource "aws_elasticache_replication_group" "redis_primary" {
  replication_group_id          = "${var.environment}-redis-primary"
  description                   = "Redis Global Datastore Primary"
  node_type                     = "cache.r6g.xlarge"
  num_cache_clusters            = 3
  parameter_group_name          = "default.redis7"
  port                          = 6379
  
  subnet_group_name             = aws_elasticache_subnet_group.redis.name
  security_group_ids            = [aws_security_group.elasticache_redis.id]
  
  at_rest_encryption_enabled    = true
  transit_encryption_enabled    = true
  auth_token                    = random_password.redis_auth.result
  
  automatic_failover_enabled    = true
  multi_az_enabled              = true
  
  snapshot_retention_limit      = 35
  snapshot_window               = "03:00-05:00"
  
  maintenance_window            = "sun:04:00-sun:06:00"
  
  tags = local.common_tags
}

resource "aws_elasticache_subnet_group" "redis" {
  name       = "${var.environment}-redis-subnet-group"
  subnet_ids = aws_subnet.private[*].id
  
  tags = local.common_tags
}

# -----------------------------------------------------------------------------
# DYNAMODB GLOBAL TABLES
# -----------------------------------------------------------------------------

resource "aws_dynamodb_table" "session_store" {
  name             = "${var.environment}-financial-session-store"
  billing_mode     = "PAY_PER_REQUEST"
  hash_key         = "session_id"
  range_key        = "timestamp"
  
  attribute {
    name = "session_id"
    type = "S"
  }
  
  attribute {
    name = "timestamp"
    type = "N"
  }
  
  attribute {
    name = "user_id"
    type = "S"
  }
  
  global_secondary_index {
    name            = "UserIdIndex"
    hash_key        = "user_id"
    range_key       = "timestamp"
    projection_type = "ALL"
  }
  
  ttl {
    attribute_name = "ttl"
    enabled        = true
  }
  
  point_in_time_recovery {
    enabled = true
  }
  
  server_side_encryption {
    enabled     = true
    kms_key_arn = aws_kms_key.dynamodb_encryption.arn
  }
  
  replica {
    region_name = var.regions[1]
    kms_key_arn = aws_kms_key.dynamodb_encryption_eu.arn
  }
  
  replica {
    region_name = var.regions[2]
    kms_key_arn = aws_kms_key.dynamodb_encryption_ap.arn
  }
  
  tags = local.common_tags
}

# -----------------------------------------------------------------------------
# KINESIS DATA FIREHOSE FOR EVENT STREAMING
# -----------------------------------------------------------------------------

resource "aws_kinesis_firehose_delivery_stream" "financial_events" {
  name        = "${var.environment}-financial-events-stream"
  destination = "extended_s3"
  
  extended_s3_configuration {
    role_arn   = aws_iam_role.firehose_s3.arn
    bucket_arn = aws_s3_bucket.data_lake.arn
    
    prefix = "financial-events/year=!{timestamp:yyyy}/month=!{timestamp:MM}/day=!{timestamp:dd}/hour=!{timestamp:HH}/"
    error_output_prefix = "errors/!{firehose:error-output-type}/year=!{timestamp:yyyy}/month=!{timestamp:MM}/day=!{timestamp:dd}/"
    
    buffering_size = 128
    buffering_interval = 300
    
    compression_format = "GZIP"
    
    dynamic_partitioning_configuration {
      enabled = true
    }
    
    processing_configuration {
      enabled = true
      
      processors {
        type = "MetadataExtraction"
        
        parameters {
          parameter_name  = "MetadataExtractionQuery"
          parameter_value = "{transactionType:.transactionType,amount:.amount}"
        }
        
        parameters {
          parameter_name  = "JsonParsingEngine"
          parameter_value = "JQ-1.6"
        }
      }
      
      processors {
        type = "AppendDelimiterToRecord"
        
        parameters {
          parameter_name  = "Delimiter"
          parameter_value = "\\n"
        }
      }
    }
    
    s3_backup_mode = "Enabled"
    
    cloudwatch_logging_options {
      enabled         = true
      log_group_name  = aws_cloudwatch_log_group.firehose.name
      log_stream_name = "delivery-stream"
    }
  }
  
  tags = local.common_tags
}

# -----------------------------------------------------------------------------
# S3 DATA LAKE WITH GLACIER DEEP ARCHIVE
# -----------------------------------------------------------------------------

resource "aws_s3_bucket" "data_lake" {
  bucket = "${var.environment}-financial-data-lake-${data.aws_caller_identity.current.account_id}"
  
  tags = local.common_tags
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data_lake" {
  bucket = aws_s3_bucket.data_lake.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.s3_encryption.arn
    }
  }
}

resource "aws_s3_bucket_public_access_block" "data_lake" {
  bucket = aws_s3_bucket.data_lake.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_lifecycle_configuration" "data_lake" {
  bucket = aws_s3_bucket.data_lake.id
  
  rule {
    id     = "transition-to-glacier"
    status = "Enabled"
    
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
    
    transition {
      days          = 365
      storage_class = "DEEP_ARCHIVE"
    }
    
    expiration {
      days = 2555 # 7 years for compliance
    }
    
    noncurrent_version_transition {
      noncurrent_days = 30
      storage_class   = "GLACIER"
    }
    
    noncurrent_version_expiration {
      noncurrent_days = 2555
    }
  }
  
  rule {
    id     = "abort-incomplete-uploads"
    status = "Enabled"
    
    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }
}

resource "aws_s3_bucket_object_lock_configuration" "data_lake" {
  bucket = aws_s3_bucket.data_lake.id
  
  object_lock_enabled = "Enabled"
  
  rule {
    default_retention {
      mode  = "COMPLIANCE"
      years = 7
    }
  }
}

# -----------------------------------------------------------------------------
# SQS DEAD LETTER QUEUE
# -----------------------------------------------------------------------------

resource "aws_sqs_queue" "fraud_dlq" {
  name                       = "${var.environment}-fraud-detection-dlq"
  delay_seconds              = 0
  max_message_size           = 262144
  message_retention_seconds  = 1209600 # 14 days
  receive_wait_time_seconds  = 20
  visibility_timeout_seconds = 300
  
  kms_master_key_id = aws_kms_key.sqs_encryption.arn
  kms_data_key_reuse_period_seconds = 300
  
  tags = local.common_tags
}

resource "aws_sqs_queue" "fraud_processing" {
  name                       = "${var.environment}-fraud-processing-queue"
  delay_seconds              = 0
  max_message_size           = 262144
  message_retention_seconds  = 345600 # 4 days
  receive_wait_time_seconds  = 20
  visibility_timeout_seconds = 300
  
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.fraud_dlq.arn
    maxReceiveCount     = 5
  })
  
  kms_master_key_id = aws_kms_key.sqs_encryption.arn
  
  tags = local.common_tags
}

# -----------------------------------------------------------------------------
# KMS ENCRYPTION KEYS
# -----------------------------------------------------------------------------

resource "aws_kms_key" "eks_secrets" {
  description             = "KMS key for EKS secrets encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "Enable IAM User Permissions"
        Effect = "Allow"
        Principal = {
          AWS = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:root"
        }
        Action   = "kms:*"
        Resource = "*"
      },
      {
        Sid    = "Allow EKS Service"
        Effect = "Allow"
        Principal = {
          Service = "eks.amazonaws.com"
        }
        Action = [
          "kms:Encrypt",
          "kms:Decrypt",
          "kms:ReEncrypt*",
          "kms:GenerateDataKey*",
          "kms:DescribeKey"
        ]
        Resource = "*"
      }
    ]
  })
  
  tags = local.common_tags
}

resource "aws_kms_key" "aurora_encryption" {
  description             = "KMS key for Aurora database encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = local.common_tags
}

resource "aws_kms_key" "ebs_encryption" {
  description             = "KMS key for EBS volume encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = local.common_tags
}

resource "aws_kms_key" "dynamodb_encryption" {
  description             = "KMS key for DynamoDB encryption (us-east-1)"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = local.common_tags
}

resource "aws_kms_key" "dynamodb_encryption_eu" {
  provider                = aws.region_eu
  description             = "KMS key for DynamoDB encryption (eu-west-1)"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = local.common_tags
}

resource "aws_kms_key" "dynamodb_encryption_ap" {
  provider                = aws.region_ap
  description             = "KMS key for DynamoDB encryption (ap-northeast-1)"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = local.common_tags
}

resource "aws_kms_key" "s3_encryption" {
  description             = "KMS key for S3 data lake encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = local.common_tags
}

resource "aws_kms_key" "sqs_encryption" {
  description             = "KMS key for SQS queue encryption"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  
  tags = local.common_tags
}

# -----------------------------------------------------------------------------
# IAM ROLES & POLICIES
# -----------------------------------------------------------------------------

resource "aws_iam_role" "eks_cluster" {
  name = "${var.environment}-eks-cluster-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "eks.amazonaws.com"
        }
      }
    ]
  })
  
  tags = local.common_tags
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.eks_cluster.name
}

resource "aws_iam_role" "eks_nodes" {
  name = "${var.environment}-eks-node-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
      }
    ]
  })
  
  tags = local.common_tags
}

resource "aws_iam_role_policy_attachment" "eks_worker_node_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.eks_nodes.name
}

resource "aws_iam_role_policy_attachment" "eks_cni_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.eks_nodes.name
}

resource "aws_iam_role_policy_attachment" "eks_container_registry" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
  role       = aws_iam_role.eks_nodes.name
}

resource "aws_iam_instance_profile" "eks_nodes" {
  name = "${var.environment}-eks-node-profile"
  role = aws_iam_role.eks_nodes.name
}

resource "aws_iam_role" "firehose_s3" {
  name = "${var.environment}-firehose-s3-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "firehose.amazonaws.com"
        }
      }
    ]
  })
  
  tags = local.common_tags
}

resource "aws_iam_role_policy" "firehose_s3_policy" {
  name = "${var.environment}-firehose-s3-policy"
  role = aws_iam_role.firehose_s3.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:AbortMultipartUpload",
          "s3:GetBucketLocation",
          "s3:GetObject",
          "s3:ListBucket",
          "s3:ListBucketMultipartUploads",
          "s3:PutObject"
        ]
        Resource = [
          aws_s3_bucket.data_lake.arn,
          "${aws_s3_bucket.data_lake.arn}/*"
        ]
      },
      {
        Effect = "Allow"
        Action = [
          "logs:PutLogEvents"
        ]
        Resource = [
          aws_cloudwatch_log_group.firehose.arn,
          "${aws_cloudwatch_log_group.firehose.arn}:*"
        ]
      },
      {
        Effect = "Allow"
        Action = [
          "kms:Encrypt",
          "kms:Decrypt",
          "kms:GenerateDataKey*"
        ]
        Resource = aws_kms_key.s3_encryption.arn
      }
    ]
  })
}

# -----------------------------------------------------------------------------
# RANDOM PASSWORDS
# -----------------------------------------------------------------------------

resource "random_password" "aurora_password" {
  length           = 32
  special          = true
  override_special = "!#$%&*()-_=+[]{}<>:?"
}

resource "random_password" "redis_auth" {
  length           = 32
  special          = true
  override_special = "!#$%&*()-_=+[]{}<>:?"
}

# -----------------------------------------------------------------------------
# CLOUDWATCH LOGGING
# -----------------------------------------------------------------------------

resource "aws_cloudwatch_log_group" "firehose" {
  name              = "/aws/kinesisfirehose/${var.environment}-financial-events-stream"
  retention_in_days = 365
  
  tags = local.common_tags
}

# -----------------------------------------------------------------------------
# DATA SOURCE
# -----------------------------------------------------------------------------

data "aws_caller_identity" "current" {}

# -----------------------------------------------------------------------------
# OUTPUTS
# -----------------------------------------------------------------------------

output "eks_cluster_endpoint" {
  description = "EKS cluster endpoint"
  value       = aws_eks_cluster.fraud_detection.endpoint
}

output "eks_cluster_certificate_authority" {
  description = "EKS cluster certificate authority data"
  value       = aws_eks_cluster.fraud_detection.certificate_authority[0].data
}

output "aurora_primary_endpoint" {
  description = "Aurora primary cluster endpoint"
  value       = aws_rds_cluster.aurora_primary.endpoint
}

output "aurora_reader_endpoint" {
  description = "Aurora reader cluster endpoint"
  value       = aws_rds_cluster.aurora_primary.reader_endpoint
}

output "redis_primary_endpoint" {
  description = "ElastiCache Redis primary endpoint"
  value       = aws_elasticache_replication_group.redis_primary.primary_endpoint_address
}

output "dynamodb_table_name" {
  description = "DynamoDB session store table name"
  value       = aws_dynamodb_table.session_store.name
}

output "kinesis_firehose_arn" {
  description = "Kinesis Firehose delivery stream ARN"
  value       = aws_kinesis_firehose_delivery_stream.financial_events.arn
}

output "s3_data_lake_bucket" {
  description = "S3 data lake bucket name"
  value       = aws_s3_bucket.data_lake.id
}

output "sqs_processing_queue_url" {
  description = "SQS fraud processing queue URL"
  value       = aws_sqs_queue.fraud_processing.url
}

output "sqs_dlq_url" {
  description = "SQS dead letter queue URL"
  value       = aws_sqs_queue.fraud_dlq.url
}
```
