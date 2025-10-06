## mermaid記法 Githubテスト
```mermaid
graph TB
    subgraph "Internet"
        User[👤 User]
        Developer[👨‍💻 Developer]
    end

    subgraph "AWS Account"
        subgraph "VPC: 10.0.0.0/16"
            subgraph "Public Subnet: 10.0.1.0/24 (ap-northeast-1a)"
                EC2[🖥️ GitLab Instance<br/>Ubuntu 20.04 LTS<br/>c5.xlarge (4 vCPU, 8GB RAM)<br/>50GB GP3 Storage]
                EIP{🌐 Elastic IP<br/>(Optional)}
            end
            
            IGW[🌍 Internet Gateway]
            RT[📋 Route Table<br/>(Public)]
            
            subgraph "VPC Endpoints (Interface)"
                EP1[🔗 SSM Endpoint]
                EP2[🔗 SSM Messages Endpoint] 
                EP3[🔗 EC2 Messages Endpoint]
            end
            
            subgraph "Security Groups"
                SG1[🛡️ GitLab Security Group<br/>Port 22 (SSH/Git)<br/>Port 80 (HTTP)<br/>Port 443 (HTTPS)]
                SG2[🛡️ VPC Endpoint SG<br/>Port 443 (HTTPS)]
            end
        end
        
        subgraph "IAM"
            Role[👤 SSM Role]
            Policy1[📜 SSMManagedInstanceCore]
            Policy2[📜 CloudWatchAgentServerPolicy]
            Profile[🆔 Instance Profile]
        end
        
        subgraph "CloudWatch"
            LogGroup1[📊 /aws/ec2/gitlab/system]
            LogGroup2[📊 /aws/ec2/gitlab/userdata]
            LogGroup3[📊 /aws/ec2/gitlab/application]
        end
        
        subgraph "Systems Manager"
            SSM[🔧 Session Manager]
        end
    end
    
    subgraph "GitLab Services (on EC2)"
        GitLabWeb[🌐 GitLab Web UI<br/>Port 80/443]
        GitLabSSH[🔑 Git SSH<br/>Port 22]
        Registry[📦 Container Registry<br/>registry.{public_ip}]
        Pages[📄 GitLab Pages<br/>pages.{public_ip}]
        PostgreSQL[🗄️ PostgreSQL Database]
        Redis[⚡ Redis Cache]
    end

    %% Connections
    User --> |HTTPS/HTTP| IGW
    Developer --> |Git SSH| IGW
    IGW --> RT
    RT --> EC2
    EC2 -.-> EIP
    EC2 --> SG1
    EP1 --> SG2
    EP2 --> SG2
    EP3 --> SG2
    
    EC2 --> Profile
    Profile --> Role
    Role --> Policy1
    Role --> Policy2
    
    EC2 --> |Logs| LogGroup1
    EC2 --> |Logs| LogGroup2
    EC2 --> |Logs| LogGroup3
    
    EC2 --> |Session Manager| EP1
    EC2 --> |Session Manager| EP2
    EC2 --> |Session Manager| EP3
    
    SSM --> |管理アクセス| EC2
    
    EC2 --> GitLabWeb
    EC2 --> GitLabSSH
    EC2 --> Registry
    EC2 --> Pages
    EC2 --> PostgreSQL
    EC2 --> Redis

    %% Styling
    classDef aws fill:#FF9900,stroke:#333,stroke-width:2px,color:#fff
    classDef ec2 fill:#F58536,stroke:#333,stroke-width:2px,color:#fff
    classDef vpc fill:#7AA116,stroke:#333,stroke-width:2px,color:#fff
    classDef security fill:#DD344C,stroke:#333,stroke-width:2px,color:#fff
    classDef iam fill:#759C3E,stroke:#333,stroke-width:2px,color:#fff
    classDef monitoring fill:#2D72B8,stroke:#333,stroke-width:2px,color:#fff
    classDef gitlab fill:#FC6D26,stroke:#333,stroke-width:2px,color:#fff
    
    class IGW,RT vpc
    class EC2,EIP ec2
    class SG1,SG2 security
    class Role,Policy1,Policy2,Profile iam
    class LogGroup1,LogGroup2,LogGroup3,SSM monitoring
    class GitLabWeb,GitLabSSH,Registry,Pages,PostgreSQL,Redis gitlab
```
