# Introduction to AWS:
**AMAZON or AWS before Service name:**
A service that are **core, standalone, or foundational. can be used independently tends to be prefixed with Amazon** like Amazon S3 or Amazon Detective or Amazon Cognito. **Services that are supportive, utility-like, or orchestration tools tend to get the AWS prefix.**

**Right sizing Concept:** the process of optimizing cloud resources by ensuring that instance types and sizes match workload performance and capacity requirements at the lowest possible cost. e.g., tolls CloudWatch, Cost Explorer(Explore right sizing recommendation)

**Cost Management and Billing:**
AWS also offers flexibility in payment options: all upfront, partial upfront, and no upfront, The more you pay upfront, the greater the discount received.

**Data Transfer Charges**
- There is no charge for inbound data transfer across all services in all regions at AWS
- Data transfer from AWS to the Internet is charged per service, with rates specific to the initiating region.
- Data transfer within AWS can be from the customer's workload to other AWS services, or it could be between different components of the customer workload, When a customer workload accesses AWS services, they may invite data transfer charges

**Value Proposition:**
- Trading Fixed Expenses for Variable Expenses: Pay for only what you use, On demand pricing.
- Massive Economies of Scale: AWS can buy hardware and run data centers much more cheaply per unit that a single mid-sized company could never negotiate.
- Eliminating Capacity Guesswork: Dynamically scale resources based on actual demand.
- Increasing Speed and Agility: Instant resource provisioning, Rapid experimentation, Scalability and flexibility, Reduced time-to-market.
- Reducing Data Center Costs
- Global Reach in Minutes: Extensive global infrastructure, Rapid deployment, Low latency, Scalability and flexibility.

**AMS Well-Architected Six Pillars:**
Operational Excellence Design Principles:
- Organize teams around business outcomes
- Implement observability for actionable insights
- Safely automate where possible
- Make frequent, smalt, reversible changes
- Refine operations procedures frequently
- Anticipate failure
- Learn from all operational events and metrics
- Use managed services

**Fixed Costs at AWS:**
- Reserved instances
- Dedicated hosting
- Enterprise support plans
- Licensing fees
- Storage commitments

**Variable Costs at AWS**
- On-demand instances
- Data transfer costs
- Storage usage
- Serverless computing
- Auto Scaling Resources

**Shared Responsibility Model:**
It splits cloud security and compliance into two parts: AWS handles security of the cloud, while you handle security in the cloud. Your exact duties depend on which AWS services you use and how much infrastructure you manage yourself.
<img width="1746" height="813" alt="Screenshot 2026-03-20 212330" src="https://github.com/user-attachments/assets/9e2f0c6e-1e57-4d12-a79e-a27b066327f9" />
<img width="1691" height="888" alt="Screenshot 2026-11-23 113927" src="https://github.com/user-attachments/assets/f3e4e12a-f2e7-49c1-937b-04576444603b" />
<img width="1070" height="560" alt="Screenshot 2026-11-23 115723" src="https://github.com/user-attachments/assets/497b242f-8b6b-47de-bf9d-22863951c240" />


# Cloud Adoption and Migration
**Cloud Adoption Resources**
- AWS Professional Services: A global team of AWS experts assist customers.
- AWS Well-Architected Framework: Helps organizations understand pros and cons of cloud adoption
- AWS Prescriptive Guidance: recommendation and best practices
- AWS Migration Acceleration Program (MAP): provides tools, best practices, and financial incentives to help customers migrate to AWS efficiently.
- AWS Training and Certification: offers courses and certifications to help individuals and teams build cloud expertise.
- AWS Cloud Adoption Framework (AWS CAF): boost business outcome through use of AWS. CAF groups capabilities in six perspectives: Business. People, Governance, Platform, security, and Operations. 

**CAF four phases:**
- Envision: Identify and prioritize transformation opportunities in line with your strategic objectives.
- Align: Identify capability gaps and cross organizational dependencies
- Launch: Deliver pilots in production and demonstrate incremental business value.
- Scale: expand pilots and business value to desired scale

**Cloud Adoption Strategies:**
- Catalyze organizational change
- Accelerate value realization
- Mitigate transformation risks
- Enhance workforce capabilities
- Align cloud initiatives with business objectives
- Cultivate a culture of continuous improvement

**Cloud Migration Strategies (7Rs):**
- Retire: Decommissioning application that are no longer needed
- Retain: Keep the applications that are not ready for migration.
- Rehost: moving applications to aws with minimal changes.
- Relocate: moving workloads to AWS without making significant modifications, typically at the hypervisor level.
- Repurchase: replaces existing applications with cloud native alternatives like SAAS
- Replatform: Optimizing applications while migrating to aws
- Refactor or Re-Architect: redesigning applications to fully leverage cloud native capabilities.

**Common Data Migration Strategies at AWS:**
- Database Migration Service (DMS), which enables continuous replication and supports heterogeneous database migrations

**AWS Migration Services for Licensing Optimization**
- AWS Migration Hub: Centralizes tracking and management of migration projects.
- AWS License Manager: Helps enforce licensing rules and track compliance during migration.
- AWS Snowball DataSync: Assist in migrating large-scale workloads efficiently while maintaining data integrity.

**AWS Services to maintain Hybrid Cloud Architecture:**
- **AWS Outpost**: Delivers fully managed physical AWS hardware racks or servers directly into your on-premises data center so you can run native AWS services locally with consistent APIs and ultra-low latency.
- **VMware Cloud on AWS**: Allows you to seamlessly migrate, extend, and manage existing on-premises VMware vSphere workloads directly on dedicated AWS cloud infrastructure using the same VMware tools
- **AWS Local Zone**s: Places core AWS compute, storage, and database infrastructure in major metro areas close to end users to deliver single-digit millisecond latency without needing your own physical data center
- **AWS Snow Family**: Provides rugged, portable physical devices for offline bulk data migration and local edge computing in remote or disconnected environments with limited network connectivity

**Billing and Cost Management:**
AWS savings plans offer up to 72% savings compared to on-demand pricing.

**Practicals:**
**Allow Billing and Cost Management for IAM user:**
Billing and Cost Management> Account> IAM user and role access to Billing information (Edit)> Activate IAM Access Update.

**Charges By Service:**
Billing and Cost Management> Bills> Charges By Service

**See forecast wether you are going to pass the free tire:**
Billing and Cost Management> Free Tire

**Budget:** (Billing and Cost Management> Budget)
It is set to get alert whenever you reach threashold budget.

# Errors
- If your application is not accessible (time out), then it's a security group issue
- If your application gives a "connection refused" error, then it's an application error or it's not launched

# Accessing AWS
- To access AWS, you have three options:
  - AWS Management Console (protected by password + MFA)A browser-based visual interface used to browse, launch, and manage AWS resources. Best for exploration, visual monitoring, and one-off tasks.**AWS CloudShell** is accessed through the AWS Management Console, though it functions as a browser-based AWS CLI environment.
  - AWS Command Line Interface (CLI): A terminal tool for running commands and scripting repetitive actions across AWS services, protected by access keys
  - AWS Software Developer Kit (SDK) - for code: Language-specific libraries (such as Python/Boto3, Java, Node.js, or Go) that wrap AWS APIs and handle request signing so applications can interact with services directly from code, protected by access keys

## AWS CloudShell:
It is accessed through the AWS Management Console, though it functions as a browser-based AWS CLI environment.

**Create Access Keys:**
IAM>Users>username>Create Access Key

**Access Key Generation**
- Access Key ID = username
- Secret Access Key = password

**AWS CLI** A tool that enables you to interact with AWS services using commands in your command-line shell
- Direct access to the public APIs of AWS services
- You can develop scripts to manage your resources
- [AWS CLI](https://github.com/aws/aws-cli)

**Configuration of AWS CLI:**
[Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
  on CMD type 'aws configure'
  enter credentials

**Commands AWS CLI**
```
aws --version     #To see the version of AWS CLI
aws configure     #To configure AWS CLI (You must have Access Key, Access Key ID from IAM or Identity Center)
aws iam list-users    #To list all users
```

**AWS SDK** AWS Software Development Kit (AWS SDK)
- Language-specific APIs (set of libraries)
- Enables you to access and manage AWS services programmatically
- Embedded within your application
- AWS CLI is built on AWS SDK for Python
- It Supports
  - JavaScript, Python, PHP, .NET, Ruby, Java, Go, Node.js, C++
  - Mobile SDK (Android, iOS, ...)
  - IoT Device SDK (Embeded C, Arduino, ...)

# EC2 (Elastic Compute Cloud/Infrastructure as a Service)
This is the **core compute service** on AWS. When you launch an EC2 instance, you follow a specific process:

- Choose an AMI (Amazon Machine Image): This is a **pre-configured template** for your instance, including the **operating system** (e.g., Linux, Windows) and any **pre-installed software**.
- Select an Instance Type: This determines the virtual hardware of your instance, such as the number of vCPUs and the amount of RAM. AWS has a wide variety of instance types optimized for different workloads (e.g., general purpose, compute-optimized, memory-optimized).
- Configure Security and Networking: You must configure a **security group**, which acts as a virtual firewall, defining which inbound and outbound network traffic is allowed. You also manage a key pair for secure SSH access to your Linux instances.

**It mainly consists in the capability of:**
- Renting virtual machines (EC2)
- Storing data on virtual drives (EBS)
- Distributing load across machines (ELB)
- Scaling the services using an auto-scaling group (ASG)
- you have stopped your EC2 instance and then started it again today. When you do so, **the public IP of your EC2 instance will change**. Therefore, in your command, or Putty configuration, please make sure to edit and save the new public IP.

**AWS compute purchasing options:**

**On-Demand Instances:**
- Pricing model: pay-as-you-go, charged per second or per hour
- Flexibility: no long-term commitment; ideal for unpredictable workloads.
- Use case: best for applications with variable demand or short-term projects
- Cost considerations: higher cost compared to reserved or spot instances

**Reserved Instances (RI)**
- Pricing model: commit to a specific instance type for 1 or 3 years
- Flexibility: standard RIS offer the highest discount but limited flexibility.
- Convertible RIs: allow instance type changes
- Use case: suitable for steady-state workloads with predictable usage\
- Cost considerations: up to 72% savings compared to on-demand pricing

**Types:**
- Standard RIS offer the highest discount but are less flexible, they can only be modified in limited
- ways, such as changing Availability Zones within the same region.
- Convertible Rls, on the other hand, allow users to exchange their reservation for another with
- different instance attributes, as long as the new configuration is of equal or greater value

**Spot Instances**
- Pricing model: uses spare EC2 capacity at discounts up to 90%
- Flexibility: can be interrupted by AWS with short notice
- Use case: ideal for fault-tolerant workloads like batch processing and big data analytics
- Cost considerations: lowest-cost option but requires workload adaptability

**Savings Plans**
- Pricing model: commit to a consistent hourly spend for 1 or 3 years
- Flexibility: applies across EC2, AWS Lambda, and AWS Fargate
- Use case: best for organizations needing flexibility across compute services
- Cost considerations: up to 66% savings compared to on-demand pricing

**Dedicated Hosts and Instances**
- Pricing model: provides physical servers dedicated to a single customer
- Flexibility: dedicated hosts allow control over instance placement
- Dedicated instances: ensure hardware isolation
- Use case: required for compliance-heavy workloads (e.g., financial or healthcare applications)
- Cost considerations: higher cost but necessary for regulatory compliance

**Capacity Reservations**
- Pricing model: reserve capacity in a specific Availability Zone without long-term commitment
- Flexibility: can be combined with savings plans or reserved instances
- Use case: ensures availability for critical workloads during peak demand
- Cost considerations: no upfront cost, but requires careful planning

**EC2 User Data**
- It is possible to bootstrap our instances using an EC2 User data script.
- **bootstrapping means launching commands when a machine starts**
- That script is only run once at the instance first start
- EC2 user data is used to automate boot tasks such as:
 - Installing updates
 - Installing software
 - Downloading common files from the internet
 - Anything you can think of The EC2 User Data Script runs with the root user

Practical
```
Advanced Detail> User Data (When Creating a new instance)
```

A Simple Bash Script to run a website on AWS's instance's public IP a static website using User Data
```
#!/bin/bash
# Use this for your user data (script from top to bottom)
# install httpd (Linux 2 version)
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
```

[**EC2 Instances Info**](https://instances.vantage.sh/)

**EC2 Naming Conventions**: m5.2xlarge
m: Instance Class
5: Generation (AWS improves them over time)
2xlarge: size within the instance class

**EC2 Instance Types:** ([**EC2 Instance Types**](https://aws.amazon.com/ec2/instance-types/))
- General Purpose-Web Servers/Code Repositories
- Compute Optimized-Compute Intensive Tasks (Starting with C mainly)
- Memory Optimized-Fast Performance to handle Large Data Sets
- Storage Optimized-Storage intensive tasks that require high, sequencial read write access to large data sets on local storage.
- Accelerated computing instances use hardware accelerators, or co-processors, to perform functions more efficiently. For example, they can perform floating point number calculations, graphics processing, or data pattern matching.
- High-performance computing (HPC) instances ideal for applications that benefit from high-performance processors such as complex simulations, deep learning, and visual effects rendering.

**Practical: Connecting to Instance SSH (Secure Shell)**
**Verify Your Setup Before Connecting:**
- **Check the EC2 Instance OS**: In the AWS EC2 console, select your instance and check Platform or Platform details under the Details tab.
- **Verify Inbound Security Group Rules**: Open the instance's Security tab, click its Security group, and inspect Inbound rules. Verification: Confirm a rule allows SSH (TCP 22) for Linux or RDP (TCP 3389) for Windows from your current IP address.
- Pick Client Software: PuTTY or OpenSSH (ssh -i) for Linux, or Remote Desktop (mstsc) / an RDP client for Windows.
- 
**On Linux and MAC:**
```
1. Make sure the instance has SSH access (port 22) enabled on Security Groups.
2. Remove if there is any space in the .pem file 
3. Open the Terminal on the folder/directory where the .pem file is located
4. chmod 0400 <file.pem>
5. ssh -i <file.pem > <hostname@Public_IPoftheInstance>
```

**On Windows CLI access:**
```
Convert .pem to .ppk in PuTTYgen: Open PuTTYgen, click Load, change the file filter to All Files (.) to find file.pem, open it, click Save private key, confirm if prompted about saving without a passphrase, and save the .ppk file.
Enter Host, Port, and Connection Type in PuTTY: pen PuTTY. Under Category > Session, enter username@public-ip (for example, ec2-user@203.0.113.10 or ubuntu@203.0.113.10) in Host Name (or IP address), keep Port at 22, and ensure Connection type is set to SSH.
Attach the .ppk Key Under SSH Auth: Connection > SSH > Auth > Credentials (or SSH > Auth in older builds), click Browse next to Private key file for authentication, and select your .ppk file.
Save, Open, and Accept Host Key: Go back to Session in the left menu, type a name under Saved Sessions, click Save, then select the saved session and click Open. On the first connection, click Accept on the PuTTY Security Alert window.
```

**EC2 Instance Connect:**
There is no SSH key option because when we connect to it It's going to upload a temporary SSH key and establish a connection this way.

<img width="1022" height="479" alt="image" src="https://github.com/user-attachments/assets/ccb58285-b15f-4bbc-a91e-739e72dc57a8" />
<img width="1717" height="919" alt="image" src="https://github.com/user-attachments/assets/908d607a-c270-4702-999a-7b1c3be9be06" />
<img width="837" height="487" alt="image" src="https://github.com/user-attachments/assets/68d9d21b-2a50-420b-9d5d-301860c21afc" />
<img width="1581" height="816" alt="image" src="https://github.com/user-attachments/assets/f21b289a-ad6c-44cb-aaea-d58b38de3d85" />

**AMI (Amazon Machine Image)**
Amazon Machine Images (AMIs) in Amazon EC2 are **pre-configured, customizable templates** that include the** operating system, software, and settings**. They allow users to quickly launch instances without manual installation, ensuring faster boot time and consistent environments.
- AMIs are built for a specific regeion, later it can be copied accross regions.

**Types AMI EC2 Instances:**
- A Public AMI: AWS provided
- Your customized AMI: You make and maintain them yourself
- An AWS Marketplace AMI: An AMI which is made by someone else. (It can also be sold)

**AMI Setup Process(From an EC2 Instance):**
1. Start an EC2 instance and customize it.
2. Stop the Instance (for data intefrity)
3. Build an AMI (this will also create EBS snapshot)
  - Right Click the on the Instance> Image and Template> Create Image
  - Name It> Create Image 
4. We can launch instances from other AMI

**EC2 Image Builder:**
Automate the creation of VM or container Images.
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/59de08f0-ce15-43b0-8494-1646503a7c31" />

**EC2 Instance Store:**
A type of temporary storage that comes physically attached to the host machine running your EC2 instance.

**Use Case:**
⚡ Temporary high-speed storage – For cache and short-term data
🧠 Big data processing – Fast handling of large datasets (Hadoop, Spark)
🔁 Scratch space – Working area for tasks like rendering or compiling
🚀 High I/O workloads – Applications needing very fast read/write speeds


| Feature     | Instance Store   | EBS           |
| ----------- | ---------------- | ------------- |
| Speed       | Very Fast ⚡      | Fast          |
| Persistence | ❌ Temporary      | ✅ Permanent   |
| Use Case    | Cache, temp data | OS, s |

**EC2 Shared Responsibility Model:**
AWS Manages:
- Infrastructure
- Replication of data for EFS drives and EBS volumes.
- Replacing faulty hardware
- Ensureing their employees can't access your data.

You Manage:
- Setting for Backup/Snapshot procedues.
- Setting up data encryption.
- Responsibility of any data on drives.
- Understanding the risks of using EC2 Instance store.

# File Storage Services:
Amazon Elastic File System (EFS): A fully managed, scalable file storage service designed for AWS cloud environments. It supports NFS.
Amazon FSx is a fully managed file storage service that enables organizations to deploy high-performance file systems in the cloud with minimal administrative overhead. for low latency, high troughput applications.


## EFS (Elastic File System):
- It is managed NFS (Network File System) that can be mounted on 100s of EC2 instances.
- It can only be used with Linux EC2 instances and can be attached multiple instanced situated in myltiple Availability Zone.
- Highly Available, Scalable, Expensive, Pay per use, No capacity planning.

| Feature        | EBS                                       | EFS                                       |
| -------------- | ----------------------------------------- | ----------------------------------------- |
| 🧩 Type        | Block storage                             | File storage                              |
| 🔗 Attachment  | Attached to **one EC2 instance** (mostly) | Can be used by **multiple EC2 instances** |
| 📁 Access      | Like a hard disk (you format it)          | Like a shared network folder              |
| ⚡ Performance  | Very high (low latency)                   | Scales automatically                      |
| 📈 Scalability | Manual resizing                           | Auto scaling                              |
| 🌐 Use Case    | OS, s                             | Shared files, web apps                    |
| 💾 Persistence | Permanent                                 | Permanent                                 |

**EFS Infrequent Access (EFS-IA):**
- Storage class that is cost optimized for files that are not accessed everyday. upto 92% lower cost compared to other EFS standard.
- If EFS-IA is enabled it will automatically move data to it based on access on last time they were accessed and Lifecycle policy.

## Amazon FSx:
Launch 3rd Party high performance file system.
Fully managed service.
Types:
FSx for Lustre (Linux + Cluster= Luster): Fully managed, high performance, scalable, low latency, fast used for High Performance Computing (HPC), used for ML, Analytics, Video Processing...
FSx for Windows file server: Fully managed, highly reliable, shared windows native shared file system, built on Windows file server.It supports all windows native protocols and Active Directory integrated.
FSx for NetApp ONTAP

**EC2 Summary:**
- EBS volumes:
    - network drives attached to one EC2 instance at a time
    - Mapped to an Availability Zones
    - Can use EBS Snapshots for backups / transferring EBS volumes across AZ

- AMI: create ready-to-use EC2 instances with our customizations
- EC2 Image Builder: automatically build, test and distribute AMIS
- EC2 Instance Store:
    - High performance hardware disk attached to our EC2 instance
    - Lost if our instance is stopped / terminated

- EFS: network file system, can be attached to 100s of instances in a region
- EFS-IA: cost-optimized storage class for infrequent accessed files
- FSx for Windows: Network File System for Windows servers
- FSx for Lustre: High Performance Computing Linux file system

## Amazon File Cache: 
A fully managed, high-speed cache service designed to accelerate file-based workloads in AWS. It automatically loads frequently accessed data into the cache and releases less-used files, ensuring optimal performance without manual intervention

# AWS Batch: 
AWS Batch is a fully managed service that plans, schedules, and executes large-scale, asynchronous batch computing workloads on AWS. a fully managed service that plans, schedules, and executes large-scale, asynchronous batch computing workloads on AWS. It automatically provisions and scales compute resources based on job volume and resource requirements.

- we create Jobs/Tasks
- We submit job to the queue
- AWS batch will schedule them based on priority based on available resources.
- Job Definition-Specify each job should run
- Environment-Where we execute the jobs.

# AWS Elastic Beanstalk: 
A fully managed service that simplifies the deployment and scaling of web applications and services. so that developers can focus on coding rather than managing infra.
<img width="1182" height="513" alt="Screenshot 2026-11-27 094335" src="https://github.com/user-attachments/assets/6b5cf868-eb6c-4fba-aab3-604119d213f3" />


## AWS Auto Scaling / EC2 Auto Scaling: 
A Compute / Management service that scales resources (and Auto Scaling Groups and Launch Templates are features inside Amazon EC2).

**AWS Auto Scaling Services:**
- Auto-Scaling Group
 - On Demand
 - Launch Template(Predictively)

**AWS Load Balancing:**
- **Application Load Balancer (ALB)** for HTTP/HTTPS traffic
- **Network Load Balancer (NLB)** for TCP/UDP/TLS traffic Layer 4
- **Classic Load Balancer (CLB)** for EC2
- **Gateway Load Balancer (GLB)** for managing 3rd party virtual appliances

**AWS Local Zones:** An extension of AWS region where you can run your latency sensitive applications each local zone must be connected to a region. a type of AWS infrastructure deployment that places core compute, storage, database, and other select services close to major population, industry, and IT centers where no full AWS Region exists.

## AWS Outposts:
AWS Outposts is a fully managed service that extends AWS infrastructure, services, and APIs to on-premises locations, providing a consistent hybrid cloud experience
<img width="1239" height="589" alt="Screenshot 2026-11-27 145516" src="https://github.com/user-attachments/assets/cd3216b4-0f45-4f3a-81d8-06090e19e192" />


## AWS Wavelength: 
Amazon Wavelength is a cloud computing service designed to bring AWS infrastructure closer to mobile users by deploying compute and storage resources at the edge of 5G networks

# Storage

Block (volume) storage stores data in fixed-sized blocks, like a traditional hard drive, low latency and high speed access.
Use Cases:
- Databases: ideal for structured data requiring fast read/write speeds
- Virtual machines: used for boot volumes and persistent storage in cloud environments
- Transactional applications: support workloads that require frequent updates

Volumes: High Availability( Percentage of time a service is up, reachable, and responding to requests over a year)
- Throughput Optimized HDD (st1) BigData
- Cold HDD (sc1) Lowest
- Provisioned IOPS SSD (i02) premium

## EBS(Elastic Block Store) Volumes
- A **network drive you can attach to your instances while they run**. **Instances> Storage**
- For a Instance By Default the root EBS volume is deleted and by default any other attached volume is not deleted after the instance is deleted they persist Data even after termination.
- They can only be **mounted to one instances at a time** except io1 and io2 volume types: this is called the EBS Multi-Attach feature. but **two EBS volumes can be attached to one instance simultaniously**. It is also possible to create a EBS Volume and keep it unattached to any instance.
- They are bound to a specific AZ (To move a volume accross zones you need to snapshot it)
- It has a **scalable** capacity

**Creating a Volume and Attach to a Instance:**
EBS> Volumes> Create Volume 
Select the volume> Actions> Attach a Volume> Select The Instance> Attach Volume

**EBS Backups:**
- Makes a **backup of your EBS volume** a point in time
- Not Necessery to detach volume when doing snapshot but it is recomended
- You can copy snapshots accross AZ or regeions

**EBS Snapshot Features:**
- EBS snapshot archive: to store a snapshot at cheaper cost, but takes 24-72 Hours to restore those snapshots
- EBS Recycle Bin:  You can configure recycle bin to restore deleting snapshots

**Creating a Snapshot and Archiving It:**
Select> Actions> Create snapshot
Select the snapshot> Actions> Archive the snapshot> 

**Retrieving a Snapshot and Creating a Volume from a snapshot:**
Select the snapshot> Right Click> Copy snapshot> Select Regeion> Copy snapshot
Select the snapshot> Actions> Create volume from snapshot

**Recycle Bin Config and Recover:**
Snapshots> Recycle Bin> Create Retention Rule> Name it> Select Resource Type (EBS Snapshot)> Create Retention Rule.
Select The resource> Recover Resources

**Amazon Data Lifecycle Policies:**
Help organizations automate the management of data retention and deletion, ensuring efficient storage utilization and compliance with regulatory requirements. cross-region and cross-account copy capabilities.

## S3 (Amazon Simple Storage Service)

- Unlike hierarchical file systems, **Amazon S3** uses a **flat namespace** where objects sit inside globally uniquely named buckets.
- allows people to store objects in buckets.
- Buckets are defined at the region level but it's a global service.
-  Naming
  - Shared Global Namespace - has a globally unique name (across all regions all accounts)
  - Account Regional Namespace - allows for "reuse" of the same bucket name across regions.
- * **Durability & Availability:** S3 Standard automatically replicates objects across **at least 3 Availability Zones** within a region (99.999999999% — 11 nines of durability).
- **Core Features:**
- **Versioning:** Preserves, retrieves, and restores every version of an object (protects against accidental deletes/overwrites).
- **Access Control:** Managed via **IAM Policies** (user/role permissions) and **S3 Bucket Policies** (resource-based JSON policies); **Block Public Access** is enabled by default.
- **CORS (Cross-Origin Resource Sharing):** Browser security mechanism allowing a web page hosted in one origin/bucket to request resources from another origin/bucket.

**Terms:**
- **Durability: How many times a object is going to be available and not lost by Amazon S3**. It's 11 9s which means (99.999999999% Durability for all storage classes)
- **Availability: Measures how readily available a S3 service is**. S3 has 99.99% availability which means not available 53 minutes a year.


**Use Cases:**
- Backup and storage
- Disaster Recovery
- Archive
- Hybrid Cloud Storage
- Application Hosting
- Media hosting
- Data lakes and big data analytics
- Software Delivery

**Objects:**
Every file is the key there is no concepts of directories here. Max object size is 50TB, if uploading more than 5GB must use multi-part upload.
- Objects(files) have a key
- Object Anatomy: Key (full object path/name) + Value/Data (0 bytes up to 5 TB per object) + Metadata (system & custom key-value tags) + optional Version ID.
- **The key IS the full path to the object**.:
  - s3://my-bucket/my_file.txt
- The key is composed of prefix + object name
- Metadata (list of text key / value pairs — system or user metadata)
- Tags (Unicode key / value pair — up to IO) — useful for security / lifecycle
- Version ID (if versioning is enabled) 

**Practical S3 Bucket Creation :**
```
Create bucket>
General for Normal use case
Directory for lowlatency use cases>
Global namespace - Must be unique across all AWS accounts and Regions (Worldwide)
Account regional namespace	- Must be unique only within your AWS account and Region(Account + Region)>
Block all Public Access is recommended>
Bucket Versioning Disable
Bucket Versioning Enable (To restore previous version of the objects>
Tags - track storage costs and organize buckets>
Default encryption - Server side encryption is automatically applied to new objects stored in this bucket>
Bucket Key reduces encryption costs as it lowers calls to aws KMS(Key management system)
create>
```

S3 Security:
- User-Based
    - IAM Policies — which API calls should be allowed for a specific user from IAM
- Resource-Based
    - Bucket Policies — bucket wide rules from the S3 console - allows cross account
    - Object Access Control List (ACL) — finer grain (can be disabled)
    - Bucket Access Control List (ACL) — less common (can be disabled)
- Encryption: encrypt objects in Amazon S3 using encryption keys.
- Bucket Settings to Block all Public access.

S3 Bucket Policies:
<img width="458" height="382" alt="image" src="https://github.com/user-attachments/assets/595a9ff1-2135-4ef5-84ec-c515fbfdee90" />

- JSON based policies
    - Resources: buckets and objects
    - Effect: Allow / Deny
    - Actions: Set of API to Allow or Deny
    - Principal: The account or user to apply the policy to
- Use S3 bucket for policy to:
    - Grant public access to the bucket
    - Force objects to be encrypted at upload
    - Grant access to another account (Cross Account)
    - EC2 Instance Roles can connect to a S3 Bucket

Practical Bucket Security:
```
Bucket><Bucket_name>>Permissions> Block public access(bucket settings) Edit>
```
```
Bucket><Bucket_name>>Permissions> Bucket Policy, Edit> Write JSON or use Policy generator>
Select Type of Policy - S3 Bucket Policy
Principal - whom?
Actions - GetObject
Amazon Resource Name (ARN) - Copy and paste the ARN from the Edit bucket policy tab and add "/*" to let all the objects of the bucket to be accessed.
Paste it into your Policy and Save Changes
```

**Practical S3 - Static Website Hosting:**
- S3 can host static websites and have them accessible on the Internet
- The website URL will be (depending on the region)
- You need to make your bucket public readable otherwise you will get 403 error.

* **Static Website Hosting Steps:**
1. Create a bucket and upload `index.html` and static assets.
2. Open `Bucket` → `Properties` → **Static website hosting** → `Enable` → specify `index.html`.
3. Open `Bucket` → `Permissions` → edit **Block public access** and uncheck *Block all public access*.
4. Attach a public read **Bucket Policy** (recommended over legacy ACLs):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET_NAME/*"
    }
  ]
}

```


**Amazon S3 -Versioning**
- You can version your files in Amazon S3
- It is enabled at the bucket level
- Same key overwrite will change the "version": l, 2, 3.
- It is best practice to version your buckets
    - Protect against unintended deletes (ability to restore a version)
    - • Easy roll back to previous version
• Notes:
- Any file that is not versioned prior to enabling versioning, will have version ID as "null"
- Suspending versioning does not delete the previous versions

**Practical Versioning:**
```
Buckets > <Bucket_name> > Properties, Bucket Versioning Edit > Enable (To enable versioning in a bucket

Buckets > <Bucket_Name>, Objects > Show versions (To see object versions)

Buckets > <Bucket_Name>, Objects, select the object versioned > Delete (To roll back to previous version, If bucket versioning is enabled object will provide a delete marker on it when attempted to deleted and if the marker is removed we can get back the object)
```

**S3 Replication (CRR & SRR)**

- Must **enable Versioning** in source and destination buckets
- CRR Cross Region Replication
- SRR Same Region Replication
- Buckets can be in different AWS accounts
- Coping is asynchronous
- Must give proper IAM permissions to S3

**Use case**:
- CRR - compliance, lower latency access, replication across accounts
- SRR - log aggregation, live replication between production and test accounts

**Practical**
```
Create <origin> bucket, Name it, Select Region, Enable Versioning  > Create <target> Bucket, Name it, Select Region(Same or different), Enable Versioning (To create the two bucket)

Management, Create Replication rule > Name it, Status Enabled, Source Bucket Apply to all objects in the bucket, Choose a bucket in this account, Browse Buckets Select the <target_bucket_name>, IAM role create new role, save  (Now you can upload object to the origin bucket and it will be replicated to the target bucket, with same version ID)
```

**S3 Storage Classes**
- Amazon S3 Standard-General Purpose
- Amazon S3 Standard-Infrequent Access (IA)
- Amazon S3 One Zone-Infrequent Access
- Amazon S3 Glacier Instant Retrieval
- Amazon S3 Glacier Flexible Retrieval
- Amazon S3 Glacier Deep Archive
- Amazon S3 Intelligent Tiering

**Use Case of each Class:** (Can move between classes manually or using S3 Lifecycle configurations)
- **Infrequent** Access: **data that is less frequently accessed, but requires rapid access when needed**, Lower cost than S3 Standard.
 - Amazon **S3 Infrequent Access (IA)**: 99.9% Availability, Disaster Recovery, Backups etc.
 - Amazon **S3 One Zone-Infrequent Access**: High Durability in a single AZ but data lost when AZ is destroyed. 99.5% Availability
- **Glacier** Storage Classes: **Low-cost** object storage, for archiving/backup, Pay for **price for storage + object retrieval cost**, **Minimum storage duration of 90 days**
 - Amazon S3 Glacier **Instant Retrieval**: **Millisecond Retrieval**, great for **data accessed once a quarter.**
 - Amazon S3 Glacier **Flexible Retrieval**: Expedited (l to 5 minutes), Standard (3 to 5 hours), Bulk (5 to 12 hours) — free 
 - Amazon S3 Glacier **Deep Archive**: Amazon Glacier Deep Archive is the **most cost-effective option if you want to archive data and do not have a retrieval time requirement**. You can retrieve data in 12 or 48 hours.

**S3 Intelligent-Tiering:**
- Small **monthly monitoring and auto-tiering fee**
- **Moves objects automatically between Access Tiers based on usage**
- There are **no retrieval charges** in S3 Intelligent-Tiering
- Frequent Access tier (automatic): default tier
- Infrequent Access tier (automatic): objects not accessed for 30 days
- Archive Instant Access tier (automatic): objects not accessed for 90 days
- Archive Access tier (optional): configurable from 90 days to 700+ days
- Deep Archive Access tier (optional): config. from 1 80 days to 700+ days

<img width="1165" height="565" alt="image" src="https://github.com/user-attachments/assets/accff1f8-40d0-4401-8afc-2d3362762439" />

<img width="1173" height="577" alt="image" src="https://github.com/user-attachments/assets/aa25ab05-7854-4146-9cff-6c19a352249f" />

**Practical S3 Storage Classes:**
```
Create a Bucket, Name it > Add files for upload, properties, Select the Class > Upload

Buckets > <Bucket_name> > <Object_name>, properties, Edit Storage class > Save Changes (To modify the storage class of an existing object)

Buckets > <Bucket_name>, Management > Create Life Cycle Rule > Name it, Apply to all objects in the bucket, Move current versions of objects between storage classes, Select the class transitions and days after object creation, Add transition to add more (To change storage class based on rules created by you)
```

**S3 Express One Zone Storage Class**: High performance single AZ storage class
- Objects stored in a Directory Bucket (bucket in a single AZ)
- **Handle 100,000s requests per second with single-digit millisecond latency**
- Up to **1Ox better performance than S3 Standard (50% lower costs)**
- High Durability (99.999999999%) and Availability (99.95%)
- **Co-locate your storage and compute resources in the same AZ (reduces latency)**
- Use cases: **latency-sensitive apps, data-intensive apps,Al & ML training, financial modeling, media processing, HPC**... Best integrated with SageMaker Model Training, Athena, EMR, Glue...

**S3 Encryption**
- **Server Side** Encryption(Default): Each **uploaded object will be encrypted by amazon S3**
- **Client Side** Encryption: **User encrypts the file before uploading it**.

**IAM Access Analyzer for S3** 
**Find resources in your account which is shared with other entities.**
- Ensures that only intended people have access to your S3 buckets
- Example: publicly accessible bucket, bucket shared with other AWS account...
- Evaluates S3 Bucket Policies, S3 ACLs, S3 Access Point Policies

**Shared Responsibility Model for S3**

AWS:
- **Infrastructure** (global security, durability, availability, sustain concurrent loss of data in two facilities)
- **Configuration and vulnerability analysis**
- **Compliance validation**

User:
- **S3 Versioning**
- **S3 Bucket Policies**
- **S3 Replication Setup**
- **Logging and Monitoring**
- **S3 Storage Classes**
- **Data encryption** at rest and in transit

### AWS Snowball
AWS Snowball Edge is essentially **a physical AWS storage/compute appliance that AWS ships to your location**. You use it when moving a very large amount of data over the internet would be too slow, unreliable, or impractical.
- Highly-secure, portable devices to collect and process data at the edge, and migrate data into and out of AWS
- Helps migrate up to Petabytes of data

Object Storage Use Case AWS Snow Family:
Large scale data migration: AWS Snowmobile can transfer petabytes of data to S3, when the bandwidth is insufficient.
Edge computing and IoT data collection: AWS Snowcone enables local storage and processing for IoT devices in remote locations, such as oil rigs, disaster zones, and military operations.
Disaster recovery and backup: enterprises leverage Snow Family devices to securely store backups in disconnected environments, ensuring data integrity and compliance
Digital forensics and cybersecurity: law enforcement agencies use AWS Snowball to securely transfer forensic data from compromised environments while maintaining chain-of-custody tracking
Historical data preservation: research institutions migrate decades of climate models, genomic databases, and astronomical data using AWS Snowmobile for long-term cloud storage

**Edge Computing**: 
- Edge computing means **processing data close to where the data is generated**, instead of always sending raw data to a centralized AWS Region first.
 - A truck on the road, a ship on the sea, a mining station underground... These locations may have limited intemet and no access to computing power
- We setup a Snowball Edge device to do edge computing
 -  Snowball Edge Compute Optimized (dedicated for that use case) & Storage Optimized
 -  Run EC2 Instances or Lambda functions at the edge
- **Use cases: preprocess data, machine learning, transcoding media**

**Practical Snow Family**
```
Snow family > Create new job, Name it, Choose Job type > Next, Select the Snow device, Select Bucket > Next > Next > Shipping Address > Save
```

**Pricing**:
- You **pay for device usage and data transfer out of AWS**
- **Data transfer IN to Amazon S3 is $0.00 per GB**

**S3 Storage Gateway:**
**Bridge between on-premises data and clouud data** in S3. Used for **exposing cloud storage data to on-premises you have to use aws storage gateway**.

**S3 Summary**
- Buckets vs Objects: Buckets have global unique name, tied to a region
- S3 security: IAM policy, S3 Bucket Policy (public access), S3 Encryption
- S3 Websites: host a static website on Amazon S3
- S3 Versioning: multiple versions for files, prevent accidental deletes
- S3 Replication: same-region or cross-region, must enable versioning
- S3 Storage Classes: Standard, IA, I Z-IA, Intelligent, Glacier (Instant, Flexible, Deep)
- Snowball: import data onto S3 through a physical device, edge computing
- Storage Gateway: hybrid solution to extend on-premises storage to S3


# Containerization and Orchastration
## ECS (Elastic Container Service)
An AWS-managed container orchestration service that lets you deploy, run, scale, and manage containerized applications without managing your own container control plane. Developers can define and run multi-container applications using Docker Compose, making it easy to transition existing workflows to AWS.
<img width="1170" height="528" alt="Screenshot 2026-11-27 094717" src="https://github.com/user-attachments/assets/1e9ed632-838e-4f04-b92c-927d5fc4fa7b" />
<img width="905" height="369" alt="Screenshot 2026-11-27 125021" src="https://github.com/user-attachments/assets/2be653cd-f790-4634-8e55-71dd4eb5ce46" />
<img width="1207" height="487" alt="Screenshot 2026-11-22 114853" src="https://github.com/user-attachments/assets/376308b6-533b-43e9-a297-45d239683743" />
<img width="1184" height="567" alt="Screenshot 2026-11-22 115816" src="https://github.com/user-attachments/assets/3d411d46-6bcf-4b75-80ff-856d95fee82c" />


## Fargate
**Launch Docker containers** on AWS, without managing the underlying infrastructure. Serverless offering, AWS just runs containers for you based on the CPU, RAM you need.

## ECR (Elastic Container Registry)
Private Docker Registry on AWS, This is where you store your Docker images so they can be run by ECS or Fargate.
features: image lifecycle management, image vulnerability scanning, Cross Region/Cross account replication, built in encryption, access control. 

<img width="538" height="326" alt="Screenshot 2026-10-28 232457" src="https://github.com/user-attachments/assets/e48886a4-795f-471e-b3a9-5ff24278a8a4" />

## EKS (Elastic Kubernetes Service)
Allows you to **launch managed Kubernetes clusters on AWS**, Kubernetes is an **open-source system for management, deployment, and scaling of containerized apps** (Docker), EKS supports hybrid and multi-cloud deployments.

<img width="1115" height="558" alt="Screenshot 2026-11-22 122451" src="https://github.com/user-attachments/assets/ad0db813-5488-4512-9e7c-26a9132b9b81" />

# Serverless
- Serverless is a new paradigm in which the developers don't have to manage servers anymore, They just deploy code/functions
- Initially... Serverless == FaaS (Function as a Service)
- Serverless was pioneered by AWS Lambda but now also includes anything that's managed: "databases, messaging, storage, etc."
- Serverless does not mean there are no servers. .. it means you just don't manage / provision / see them
- e.g., S3, DynamoDB, Fargate, Lambda

## Lambda
Function as a service, which executes code and respond to events. 

**Features:**
- Virtual functions — no servers to manage!
- Limited by time - short executions
- Event-Driven: functions get invoked by AWS when needed
- Scaling is automated!
- Easy Pricing:
  - Pay per request and compute time
  - Free tier of I AWS Lambda requests and 400,000 GBs of compute time
- Integrated with the whole AWS suite of services
- Integrated with many programming languages (e.g., Node.js(JavaScript), Python, Java, C# (.NET Core) / Powershell, Ruby, Custom Runtime API (community supported, example Rust or Golang))
- Easy monitoring through AWS CloudWatch
- Easy to get more resources per functions (up to 10GB of RAM!)
- Increasing RAM will also improve CPU and network!

**Use case:** 
- Building Serverless APIs
- Real time file processing/ streaming data processing 
- Automative DevOps tasks
- Data transformation in ETL pipelines
- Scheduled CRON jobs
- Mass emailing
- Event-driven notifications
- IoT backend processing

**Pricing**
<img width="762" height="291" alt="image" src="https://github.com/user-attachments/assets/84822098-e801-41e3-be73-a82f8e965124" />

**Lambda Hands on**
```
Visualization of Lambda
Lambda> Functions> go to URL write begin instead off functions> Select a language Run, Next> Next.  

Creating a function
Lambda> Functions> Create function> Use a blueprint, choose Hello world python, Name it, Create function.

Testing a function
Lambda> Functions> function_name> Test, Test.

Triggers
Lambda> Functions> function_name> Triggers, Add trigger> Select the trigger, Add.
```
Notes:
- a function needs an IAM role to write on cloudwatch.

## AWS Fargate: 
A serverless compute engine that enables users to run containers without managing servers, allowing applications to scale automatically based on demand.

# Networking
- **Public Subnet** - Route Table has a internet gateway
- **VPN only Subnet** - Route Table has a virtual private gateway
- **Managed prefix list**: A reusable collection of IP address ranges (CIDR blocks) that you can reference in security groups and route tables instead of listing each IP range separately.
- **DHCP options set:** A group of network configuration settings—such as DNS servers, domain names, and NTP time servers—that are automatically passed to EC2 instances when they launch or renew their IP lease
- **Internet Gateway(IPv6):** A dual stack IPv4, IPv6 logical gateway, and configure subnet specifically to operate with IPv6.
- **VPC peering connection:** A direct, one-to-one networking link between two Virtual Private Clouds (VPCs) that lets resources in either network communicate using private IP addresses as if they were on the same network.
- **Endpoint:** Virtual interface which allows private conversations between your VPC instances and supported aws services. Without having Public IP, IGW, NAT, and still have asecure and scalable communication within AWS network cloud.
- VPC Endpoint Service: what you create when you host an application in your VPC and want to share it privately with other AWS accounts or VPCs. Custom applications or aws services that are exposed via private link.


## VPC: 
your own private, logically isolated virtual network inside the AWS cloud where you launch and connect your resources

* **Availability Zone:** one or more discrete data centers with redundant power,networking, and connectivity. (each region has minimum 3 and maximum 6 AZ). They're separate from each other, so that they're isolated from disasters.
* **Edge Location:** Point of Presence (PoP) in the AWS global network located close to end users—typically in major cities worldwide—that caches content, terminates connections, and runs lightweight edge logic to reduce latency.
* **Region:** A **cluster of Datacenters.**

**Practical Creating VPC:**
```
VPC> Create VPC> VPC only> Name tag> IPv4 CIDR manual input> 
Create Subnet> 
Create EC2 instance with the VPC and Subnet created
```

**AWS Internet Access Flow for a VPC:**
Create internet gateway> Name tag> create > attach to VPC> Auto assign public IP> Name the security group>

**VPC Endpoint** 
is the resource you create inside your VPC to privately connect to an AWS service or a third-party/internal Endpoint Service.
**Two Types:**
- Interface Endpoint (powered by PrivateLink): Creates an Elastic Network Interface (ENI) with a private IP address directly inside your subnet. You attach security groups to it and use it to privately reach most AWS services (like SQS, KMS, Secrets Manager, CloudWatch)
- Gateway Endpoint (does not use PrivateLink): A free, route-table-based target used exclusively for Amazon S3 and Amazon DynamoDB. You add an entry in your route table pointing S3/DynamoDB traffic to the gateway endpoint ID instead of creating an ENI in your subnet.

**Network Security**
- AWS-Security Groups
- Azure-NSG
- GCP-Firewall Rules

**AWS NAT Gateway:** 
A managed Network Address Translation service that lets resources in a private subnet start outbound connections to external destinations—like the public internet, other VPCs, or on-premises networks—while blocking unsolicited inbound connections from outside.

| Feature                             | Custom NAT EC2 | AWS NAT Gateway     |
| ----------------------------------- | -------------- | ------------------- |
| Runs on EC2                         | ✅              | ❌                   |
| You manage OS                       | ✅              | ❌                   |
| You configure NAT                   | ✅              | ❌                   |
| CloudWatch monitoring               | ✅              | ✅                   |
| AWS manages infrastructure          | ❌              | ✅                   |
| Automatic infrastructure redundancy | ❌              | ✅                   |
| You pay EC2 + other resources       | ✅              | NAT Gateway pricing |

**Egress only internet gateways:** IPv6 version of NAT gateway.

## ELASTIC IP (EIP): 
A static public IPv4 address in AWS that you can associate with an EC2 instance or other supported resources and keep even when the underlying instance is stopped or restarted.

## AWS Site-to-Site VPN (Managed)
a fully managed service that creates a secure, encrypted IPsec connection between your on-premises network (such as a data center or branch office) and your Amazon VPCs or AWS Transit Gateway over the public internet using IPsec tunnels. Put Virtual Private Gateway on the route table of a private subnet it will become VPN only subnet.
<img width="1857" height="969" alt="Screenshot 2026-11-29 115052" src="https://github.com/user-attachments/assets/9a5965fe-7318-40ec-a698-833ad7a8222d" />
<img width="913" height="416" alt="Screenshot 2026-11-29 115135" src="https://github.com/user-attachments/assets/cc96ad1c-66e5-4ae6-8510-58f2317aa748" />

<img width="1852" height="960" alt="Screenshot 2026-11-26 232809" src="https://github.com/user-attachments/assets/ae70e799-a303-48e2-95b7-13c6bc63608d" />


## AWS Direct Connect:
Establishes a dedicated, private physical network connection between your on-premises data center, office, or colocation environment and AWS—completely bypassing the public internet.

**AWS Support for Multi-Region Deployments:**
## Amazon Route 53: 
A scalable **cloud DNS (Domain Name System)** Routes user DNS traffic across multiple AWS Regions using latency, geolocation, or failover routing policies and health checks.
**Features:**
- Domain Registration & DNS Management
- Traffic Routing & Load Balancing
- Health Checks & Monitoring
- Security & Compliance

## AWS Global Accelerator: 
A networking service that improves the availability and performance of applications for global users by directing user traffic over the low-latency AWS private global network to healthy multi-region endpoints using static anycast IP addresses, instead of the public internet.
<img width="1580" height="900" alt="Screenshot 2026-11-29 114611" src="https://github.com/user-attachments/assets/f9dae519-f1d4-4429-97f0-37bdb9fcf9b5" />

<img width="787" height="432" alt="Screenshot 2026-11-26 234657" src="https://github.com/user-attachments/assets/a0aa0ca4-3cbf-4948-b256-1d7cc590f812" />


## AWS Transit Gateway:
A **central network hub (cloud router)** fully managed, regional Layer 3 virtual router that connects multiple VPCs, AWS accounts, on-premises networks, and VPNs across multiple AWS Regions via inter-region peering to centralize multi-region routing, together in one place instead of wiring up dozens of separate point-to-point connections, in a clean hub-and-spoke topology.
<img width="873" height="499" alt="Screenshot 2026-11-26 234021" src="https://github.com/user-attachments/assets/e800a56a-e0cc-4629-80d5-a73596725aba" />


- S3 Cross-Region Replication: Automatically copies new or updated S3 objects across different AWS Regions for low-latency regional access, compliance, or disaster recovery.
- AWS CloudTrail: Records account API activity and management events across all AWS Regions into a central audit log for multi-region visibility and governance.

**Local Gateway (LGW):** a Layer 3 virtual router that connects your AWS Outposts rack subnets to your on-premises network.

**Local Network Interface (LNI):** a Layer 2 logical network interface attached directly to an EC2 instance running on AWS Outposts servers (compact 1U/2U rack-mountable servers).

**Elastic Network Interface (ENI)** is a logical networking component in an Amazon VPC that represents a virtual network card, giving AWS resources like EC2 instances network connectivity.

**Carrier Gateway:** specialized VPC networking component used exclusively with AWS Wavelength to connect edge compute workloads inside a telecom carrier's 5G network to mobile devices and the public internet.



## AWS PrivateLink: 
it establishes secure, private, one-way connections between VPCs, AWS services, and on-premises networks.

**Practical Configuration:**
```
VPC> PrivateLink and Lattice, Create endpoint>
```

---

# AWS Databases & Storage:
A **database** stores, organizes, and retrieves structured or semi-structured data efficiently.

**Managed vs. Unmanaged (Self-Managed) Databases:**
* **Unmanaged (DB on EC2):** Full OS/root/SSH access and custom engine control, but you handle installation, OS patching, backups, clustering, and failover manually.
* **Managed (RDS, Aurora, DynamoDB, etc.):** AWS automates provisioning, OS patching, continuous backups with **Point-in-Time Recovery (PITR)**, CloudWatch/Performance Insights monitoring, Read Replicas, Multi-AZ failover, and maintenance windows. *(Trade-off: no SSH access to the underlying host.)*

**1. Relational Databases (SQL / OLTP)**
Data is organized into **tables (rows & columns)** with fixed schemas, primary/foreign keys, and SQL queries. example of managed SQL services on AWS Amazon RDS, Amazon Aurora. A relational database is a collection of structured data items with pre-defined relationships between them

**Database ACID Properties:**
- Atomicity is where a transaction is treated as a single unit of operation, meaning it either completes fully or fails completely
- Consistency is where transactions must bring the database from one valid state to another, ensuring integrity
- Isolation is when transactions are executed independently, preventing them from interfering with each other
- Durability means that once a transaction is successfully committed, the changes are permanently recorded

**Use Case:**
- E-commerce applications
- Content management systems (CMS)
- Enterprise Application
- Business analytics
- Financial services

## Amazon RDS (Relational Database Service)

* **Supported Engines:** MySQL, PostgreSQL, MariaDB, Oracle, Microsoft SQL Server, IBM Db2, and Amazon Aurora.
* **Instance Roles:** **Primary (Master)** handles reads and writes; **Read Replicas (Standby/Slave)** handle read-only traffic.
* **Deployment Topologies:**
* **Multi-AZ (High Availability / DR):** Synchronous replication to a standby instance in another Availability Zone (1 standby for RDS, or 2 readable standbys with Multi-AZ DB Clusters). Automatic failover; no manual read scaling on standard single-standby Multi-AZ.
* **Read Replicas (Read Scalability):** Asynchronous replication (up to **15** replicas) to offload read-heavy traffic; replicas can be promoted to standalone databases.
* **Multi-Region Read Replicas:** Cross-region replication for regional disaster recovery and low-latency local global reads (writes still route to the primary region; incurs cross-region data transfer costs).

## Amazon Aurora & Aurora Serverless

* **Architecture:** AWS-proprietary, cloud-optimized relational engine compatible with **MySQL** (up to 5x faster than standard RDS MySQL) and **PostgreSQL** (up to 3x faster than standard RDS PostgreSQL).
* **Storage & Cost:** Distributed, fault-tolerant storage auto-scales in **10 GB** increments up to **256 TB** across 3 AZs (6 copies). Costs roughly ~20% more than standard RDS, often offset by higher throughput.
* **Aurora Serverless:** Automatically starts up, shuts down, and scales compute capacity per second based on demand—ideal for intermittent, unpredictable, or dev/test workloads with zero capacity planning.
 * Serverless v1: On demand auto scaling for workloads that have unpredictable usage pattern.
 * Serverless v2: Fine grained instant scaling for pay only for resource consumed.
* **Aurora DSQL:** Serverless, distributed SQL database (PostgreSQL-compatible) designed for virtually unlimited horizontal scale and active-active multi-region strong consistency.

**Engine Selection Cheat Sheet**
| Workload / Use Case | Recommended Service / Engine |
| --- | --- |
| Simple web application | RDS MySQL / MariaDB |
| Complex queries, geospatial, or vector search (`pgvector`) | RDS PostgreSQL / Aurora PostgreSQL |
| Enterprise legacy / commercial licensing | RDS Oracle / SQL Server / IBM Db2 |
| High-scale, cloud-native relational app | Amazon Aurora |
| Globally distributed active-active SQL | Aurora DSQL |
| Serverless key-value / predictable high-scale | Amazon DynamoDB |

---

**2. NoSQL Databases (Non-Relational)**

Flexible schemas (key-value, document, wide-column, graph) built for massive applications that demand large data volume, low latency, and flexible data models. *(Cross-cloud equivalents: AWS DynamoDB, Azure Cosmos DB, GCP Firestore / Bigtable.)*

**Advantage:**
- Flexibility: NoSQL databases provide schema-less designs, allowing for rapid development and adaptability to changing data structures
- Scalability: designed to scale horizontally, distributing data across multiple servers to handle large workloads efficiently
- High performance: optimized for specific data models, NoSQL databases deliver fast read/write operations
- Highly functional: offer purpose-built APIs and data types tailored for different use cases

**Use Case:**
- Real-time data management
- Session management
- IoT applications
- Fraud detection and risk assessment
- High-traffic web applications

* **Amazon DynamoDB:**
* Serverless, fully managed **Key-Value & Document** database replicated across 3 AZs.
* Delivers consistent **single-digit millisecond latency** at virtually any scale (trillions of rows, millions of requests/sec).
* Secured via **IAM**; offers **Standard** and **Infrequent Access (IA)** table classes.
* **DynamoDB Accelerator (DAX):** Fully managed in-memory cache exclusively for DynamoDB, cutting read latency from milliseconds to **microseconds** (10x improvement). *(Unlike ElastiCache, DAX is tightly coupled to DynamoDB.)*
* **DynamoDB Global Tables:** Multi-region, **active-active** replication allowing local reads and writes in every participating AWS Region.


## Amazon DocumentDB:
Managed JSON document database (**MongoDB-compatible**). Uses Aurora-style decoupled storage that auto-scales in **10 GB** increments across 3 AZs.

## Amazon Keyspaces:
Managed, serverless **Apache Cassandra-compatible** wide-column database.

## Amazon Neptune:
Managed **Graph** database (replicated across 3 AZs, up to 15 read replicas) optimized for highly connected relationships—social networks, fraud detection, recommendation engines, and knowledge graphs. It can store billions of relationships and querying them with millisecond latency.

**Use cases:**
- Recommendation engines
- Knowledge graphs
- fraud detection
- Drug discovery
- Network Security

---

**3. In-Memory & Caching Services**
A memory-based database is a high-speed database that stores all data in RAM, eliminating the need for disk access and enabling microsecond read latency and single-digit millisecond write latency.

## Amazon Redis ElastiCache:
Managed **in-memory caching** supporting **Valkey**, **Redis OSS**, and **Memcached**. Offloads read-heavy database queries and stores ephemeral session state with sub-millisecond latency.

## Amazon MemoryDB:
Durable, **in-memory primary database** (compatible with Valkey and Redis OSS) that uses a Multi-AZ transactional log so data persists safely across restarts while keeping microsecond read performance.

---

**4. Analytics, Data Warehousing & Specialized Databases**

## Amazon Redshift:
A fully managed, petabyte-scale cloud data warehouse service designed for fast data analytics and business intelligence (BI) using standard SQL.

## OLAP(Online Analytical Processing):
petabyte-scale data warehouse using **columnar storage** and **Massively Parallel Processing (MPP)** with a PostgreSQL-based SQL interface.

## Redshift Serverless:
automatically provisions and scales compute for variable BI/reporting workloads without cluster management.

## Amazon Athena:
Open source framework to Analyze prepare and integrate data for analytics. a serverless query service that allows users to analyze data directly in Amazon S3 using standard SQL. Serverless interactive SQL query engine (built on Trino/Presto) that queries data directly in **Amazon S3** (CSV, JSON, ORC, Avro, **Parquet**). Priced at **$5.00 per TB scanned**—use columnar/compressed formats like Parquet and partitioning to cut scan costs.
**Use Cases:**
- Ad-hoc querying
- Log analysis
- Data lake analytics
- Business intelligence reporting
- Machine learning data preparation
<img width="1151" height="611" alt="Screenshot 2026-12-02 091120" src="https://github.com/user-attachments/assets/c3393580-8082-4273-8e43-9fcea4bd5424" />


## Amazon EMR (Elastic MapReduce):
Managed big-data clusters running **Apache Hadoop, Spark, Hive, HBase, Presto, and Flink** on EC2 (supports Spot Instances & auto-scaling) for large-scale data processing and ML. Open source framework to Analyze prepare and integrate data for analytics.
Use Cases:
- Log processing and analytics
- Large ETL data movement
- Risk modeling and threat analytics
- Ad targeting and Clickstream Analytics
- Genomics data analysis
- predictive analytics
<img width="1158" height="571" alt="Screenshot 2026-12-02 092648" src="https://github.com/user-attachments/assets/fb2b7f24-d809-48c6-8e74-5cf549e8fee9" />


## AWS Glue:
Serverless **ETL** (Extract, Transform, Load) service discover prepare integrate all your data from any data source in scale, manage your data in centralized data catalog.
- Accelerate data pipeline development
- Scale on demand
- Reduce operational complexity
- Generative Al assistance.

## Amazon QuickSight:
Popular cloud-native, serverless Business Intelligence (Bl) service Customers can easily embed analytics to differentiate their applications in a scalable way End-users can ask questions in their natural language and receive answers with pertinent visualizations and dashboards.
**Use Cases:**
- Interactive dashboards
- Ad-hoc analysis
- Embedded analytics
- Automated data insights
- Paginated reporting
- IoT and big data analytics

## Amazon Timestream:
Serverless **time-series database** for IoT telemetry, metrics, and event logs—automatically tiers recent data in memory and historical data to magnetic storage.

## Amazon Managed Blockchain:
Managed service to join public networks or build private consortium networks using **Hyperledger Fabric** or **Ethereum**.

## AWS Database Migration Service (DMS):
Migrates databases to AWS with minimal downtime (source stays live during migration). Supports **homogeneous** (e.g., Oracle → Oracle) and **heterogeneous** (e.g., SQL Server → Aurora, using the AWS Schema Conversion Tool) migrations.

## Schema Conversion Tool (AWS SC T): 
Offers two schema conversion solutions to make heterogeneous database migrations predictable, fast, secure, and simple.

---

**5. Quick Reference: Database & Analytics Summary**

| Category | AWS Service(s) |
| --- | --- |
| **Relational (OLTP)** | Amazon RDS, Amazon Aurora, Aurora DSQL |
| **Key-Value & Document (NoSQL)** | Amazon DynamoDB (+ DAX), Amazon DocumentDB, Amazon Keyspaces |
| **Graph & Time-Series** | Amazon Neptune (Graph), Amazon Timestream (Time-Series) |
| **In-Memory Cache / DB** | Amazon ElastiCache (Cache), Amazon MemoryDB (Durable DB) |
| **Data Warehouse (OLAP)** | Amazon Redshift / Redshift Serverless |
| **Big Data & Serverless SQL** | Amazon EMR (Hadoop/Spark), Amazon Athena (SQL on S3) |
| **ETL, BI & Migration** | AWS Glue (ETL/Catalog), Amazon QuickSight (BI), AWS DMS (Migration) |

---

**6. Hands-On CLI / Console Quick Notes**
* **RDS Creation & Snapshots:**
* *Create:* `Aurora and RDS` → `Databases` → `Create database` → choose engine (`MySQL`), template (`Free tier`), credentials, and VPC.
* *Snapshot:* `Databases` → select DB → `Actions` → `Take snapshot` (snapshots can be shared across accounts, copied to other regions, and restored as new DB instances).


* **DynamoDB Table & Items:**
* *Create:* `DynamoDB` → `Tables` → `Create table` → set Table name + **Partition Key** (and optional Sort Key).
* *Insert:* `Tables` → select table → `Explore table items` → `Create item` → add attributes.



---

# AWS Lambda
Serverless
Instead of managing servers, operating systems, scaling, or deployment infrastructure, you just upload a function and define what should trigger it.
- No server management
- Auto scaling
- Pay per execution (You don't need to pay even when nobody is using your app)

**When to Use Serverless:**
- Event-driven apps
- APIs
- Automation
- File processing

**When not to use Serverless:**
- Long running tasks
- Full control needed
- Constant Workloads

**CSP's Serverless Service Names**
- AWS-Lambda
- Azure-Functions
- GCP-Cloud Functions

**Terms**
- **ECR (Elastic Container Registry)** is a private repository that **stores and manages Docker container images**.Similar to Docker Hub, but managed by AWS.
- **ECS(Elastic Container Service)** is the **orchestration service** that deploys, runs, and scales those containers.
- **FaaS (Function as a Service)** cloud computing model where you **write and deploy small pieces of code called functions**, and the **cloud provider runs them only when triggered by an event**.
- **Ephemeral storage** in AWS Lambda is temporary local /tmp disk space used during function execution for intermediate files and processing, after process is done, temporary storage is deleted.
- **SQS Simple Queue Service** A managed message queuing service that acts as a buffer and event source for serverless functions
- **SNS Simple Notification Service**-One to many
- **EventBridge** executes at a perticular time
- GCP **Pub/Sub** Public means send message, Subscribe means receive message

**AWS Lambda Function Creation Flow (Practical)**
```
Lambda> Create function> Name it> select runtime> Create Function> Configuration> Triggers> Add trigger> Select Trigger, Bucket Name, Event Type, click I acknowledge, Add > Permissions> Resource-based policy statements, Add permissions> Enter Statement ID> Enter Principal> Select Action> Save> Code, Write Code> Deploy> Test 
```

**Why AWS Lambda**
- Deep integrations (API Gateway, SQS, SNS, EventBridge)
- Highly scalable & reliable
- Strong IAM security
- Widely used in production systems

**Architecture:**
User Action> API Gateway> Lambda> SQS> Lambda> WhatsApp API

**Why Azure Functions** 
- Easy to develop (especially .NET)
- Built-in bindings (less code)
- Great for enterprise/internal tools

**Architecture:**
HTTP Trigger> Function> Queue> Function> WhatsApp API

**Why Google Cloud Functions**
- Fast deployment
- Cost-effective
- Strong event-driven model (Pub/Sub)

**Architeqture:**
Event> Pub/Sub> Function> WhatsApp API

GCP Generation 1 (Gen 1) and Generation 2 (Gen 2) refer to two different runtimes/architectures for serverless functions.
| Feature              | Gen 1                            | Gen 2                                     |
| -------------------- | -------------------------------- | ----------------------------------------- |
| Platform             | Original Cloud Functions runtime | Built on Cloud Run                        |
| Scaling              | Basic autoscaling                | Better autoscaling + more control         |
| Concurrency          | 1 request per instance           | Multiple concurrent requests per instance |
| Performance          | Good                             | Faster startup / better throughput        |
| Event Triggers       | Limited set                      | Broader via Eventarc                      |
| Timeout Limits       | Lower                            | Higher                                    |
| CPU / Memory Control | Basic                            | More flexible                             |
| Networking           | Simpler                          | Better VPC/network integration            |
| Traffic Handling     | Less customizable                | More production-grade                     |

# Application Integration Services:
## Amazon EventBridge: 
Amazon EventBridge is a serverless event bus designed to help customers build event-driven architectures and SaaS applications at scale.
Features:
- Application integration
- DevOps automation
- Monitoring and alerts
- Data pipelines
- Event-driven security
- Resource scheduling

## Amazon Simple Notification Service(Amazon SNS): 
enables high-throughput, push-based messaging across distributed systems, microservices, and event-driven applications. SNS facilitates two types of notifications: A2A (Application-to-Application) for system communications and A2P for direct customer messaging.
<img width="1817" height="810" alt="Screenshot 2026-12-06 092814" src="https://github.com/user-attachments/assets/3249f3e3-1644-4d17-b4ae-58f4e9463d1c" />

## Amazon Simple Email Service: 
Amazon Simple Email Service (Amazon SES) is a cloud-based email platform designed for high-volume email sending and receiving.
<img width="1209" height="550" alt="Screenshot 2026-12-06 102125" src="https://github.com/user-attachments/assets/e1fb17d2-fabe-4e8d-be62-b295edc9c969" />

## Amazon Simple Queue Service (Amazon SQS): 
provides fully managed message queuing for microservices, distributed systems, and serverless applications.
<img width="1138" height="544" alt="Screenshot 2026-12-06 093317" src="https://github.com/user-attachments/assets/a83b6828-d8b0-4087-b4f6-0531cee61ae1" />


# Load Balancer:
servers that forward internet traffic to multiple servers downstream.

## ELB (Elastic Load Balancer) Service
managed load balancer.

**Why ELB**
- **auto upgrades, maintenance, high availability**
- **Less Configuration** but more costly compared to load balancer configuration on EC2 Instances.



<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e56cd2f0-ccd5-42b0-b6d8-0c2f91114e66" />


**Types of load balancer in AWS**
- Application Load Balancer (HTTP/HTTPS only) - Layer 7
- Network Load Balancer (TCP/UDP) - Layer 4
- Gateway Load Balancer (GENEVE protocol on IP Packets) - Layer 3
- Classic Load Balancer (retired in 2023) -Layer 4,7

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/457282ea-1a9a-4151-affc-4e9091ec1d98" />

| Load Balancer Type                  | Layer                 | Best For                               | Protocols Supported          | Key Features                                                   |
| ----------------------------------- | --------------------- | -------------------------------------- | ---------------------------- | -------------------------------------------------------------- |
| **Application Load Balancer (ALB)** | Layer 7 (Application) | Web apps, APIs, microservices          | HTTP, HTTPS, WebSocket, gRPC | Path-based routing, host-based routing, SSL termination        |
| **Network Load Balancer (NLB)**     | Layer 4 (Transport)   | High-performance apps, TCP/UDP traffic | TCP, UDP, TLS                | Ultra-low latency, static IP, handles millions of requests/sec |
| **Gateway Load Balancer (GWLB)**    | Layer 3 + 4           | Security appliances, firewalls         | IP packets (GENEVE)          | Routes traffic through virtual firewalls / IDS / IPS           |

**Load Balancer Creation Practical:**
Create 2 Instances with Amzon Linux> Don't select key pair because we dont need SSH capability we can use EC2 Instance Connect if we ever need to> Select existing security group, launch wizard 1(which will allows HTTP traffic and SSH traffic into our EC2 Instance> Add EC2 User Data in Advanced details
```
#!/bin/bash
# Use this for your user data (script from top to bottom)
# install httpd (Linux 2 version)
yum update -y
yum install -y httpd
systemctl start -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
```
Go to Load Balancers> Create Load Balancer> Select load balancer type as Application Load Balancer, Create> Name it> Internet-facing> IPv4> Deploy in all AZ> Create a new security group to only allow HTTP traffic, Name it, Inbound Rules-Type HTTP  Source 0.0.0.0/0(anywhere), create security group> Select the security group created> Listeners and routing, protocol HTTP, Create target group, Instances, Name group, Next> Select both Instances, Include as pending below, create target> Select the target group on Listeners and routing> Create Load Balancer> View Load Balancer

Note: You can check your instance heath by going to EC2> Target groups> Specific Target Group> Health Checks.

Outcome: Now you can access the website using the DNS name of the load balancer each time you refresh the website is switched between those two different instances.

**Auto Scaling Groups (Saves Cost)**
- Scale Out (Add EC2 instances) to match an increased load
- Scale in (remove EC2 instances) to match a decreased load
- Automatically register new instances to a load balancer
- Replace unhealthy instances

**Types of Scaling Strategies for ASG:**
- Manual Scaling
- Dynamic Scaling: Respond to changing demand (e.g., Simple/Step Scaling: when a CloudWatch alarm is triggered (example CPU>70%) then add 2 units, Target Tracking Scaling: I want the average ASG CPU to stay at around 40%, Scheduled Scaling: Anticipate a scaling based on known usage patterns)
- Predictive Scaling: Uses ML to predict future traffic ahead of time based on past records.


**Pratical**
```
EC2> Auto Scaling Groups, Create an Auto Scaling Group> Name It, Create a Launch Template> Name It, Select Instance Configuration, Enter the User Data, Create Launch Template> Select the Launch template, Next> Select the AZ you want the instances to be, and Balanced best effort, Next> Attach to an existing load balancer if load balancer already created, select target groups, Turn on Elastic Load Balancing health checks, Next> Desired capacity 2, max capacity can be hire than desired capacity, Next> Next> Next> Create Auto Scaling Group.

EC2> Target Group> Click on the ASG> Health checks> Edit, (To change the health check timings)

EC2> Load balancer> Copy the DNS Name and open that on browser (To check if the both load balancer is working, It will only work if the User data of these instances are for web hosting)

EC2> Auto Scaling groups> ASG_name> Click on one Instance, Terminate Instance (To see if the ASG is adding the desired number of instances go to Activity of the ASG)

EC2> Auto Scaling groups> ASG_name> Details, Edit (To change the capacity of the ASG)

EC2> Auto Scaling groups, Select the ASG and Delete (To terminate the instances)
```

* **Custom VPC:** A private, isolated virtual network you create in the cloud to securely host and organize your resources.
* **Public Subnet:** A designated range of IP addresses within a VPC that has a route directly to the internet.
* **Internet Gateway:** A VPC component that enables communication and traffic flow between resources inside your VPC and the internet.
* **Route Table:** A set of rules (routes) that determines where network traffic from your subnet or gateway is directed.
* **NACL (Network Access Control List):** A stateless subnet-level firewall that controls inbound and outbound traffic using allowed and denied rules. Operates at the subnet level, useful for blocking specific IP ranges or prefixes.
* **Security Group:** A stateful virtual firewall at the instance or resource level that controls allowed inbound and outbound traffic.

<img width="1117" height="425" alt="image" src="https://github.com/user-attachments/assets/03f5cd9d-79e0-456e-b483-7134a1bba0c0" />




# AWS Governance Concepts
- Identity and access management (IAM)
- Continuous monitoring and logging
- Network and edge security
- Data security and encryption
- Auditing and compliance(AWS Artifact and AWS Config)

**AWS Compliance Services:**
- **Amazon GuardDuty**: Continuously monitors AWS accounts, workloads, and logs for malicious activity and anomalous behavior. 
- **AWS Security Hub:** Aggregates and displays a central view of your security posture and compliance status.
- **AWS Audit Manager:** Helps continuously audit AWS usage to simplify compliance and risk assessments.

## AWS Config: 
Tracks, records, and evaluates AWS resource configurations and changes over time against desired settings.   

## AWS Artifact: 
Self-service portal for on-demand access to AWS security and compliance reports and legal agreements. 

## AWS Artifact Reports: 
Provides downloadable AWS compliance and security documents.

## AWS Artifact Agreements: 
Lets you review, accept, and track legal and regulatory agreements for your account or AWS organization.

## AWS Compliance Center: 
Hub for researching cloud-related regulatory and compliance requirements.

**AWS License Service:**
## AWS License Manager: 
Powerful tool designed to help organizations manage their software licenses across AWS and on-premises environments. It also provide builtin dashboards.

# AWS Security 

AWS Security focuses on protecting cloud resources, applications, data, identities, and networks from unauthorized access, attacks, and data breaches.

**1. AWS Security Monitoring and Threat Detection**

## 1.1 AWS Security Hub
**Definition:** AWS Security Hub is a centralized security service that collects security findings from multiple AWS services and provides a single view of your cloud security posture.

**Key Features:**
- Centralized security monitoring.
- Automated security and compliance checks.
- Aggregates findings from services like GuardDuty and Inspector.
- Supports automated remediation.
- Can integrate with SIEM tools like Splunk.

**Remember:** Security Hub = One dashboard for AWS security.

## 1.2 Amazon GuardDuty
**Definition:** Amazon GuardDuty is an intelligent threat detection service that continuously monitors AWS environments to identify suspicious activities and potential security threats.

**Data Sources:**
- CloudTrail logs.
- VPC Flow Logs.
- DNS logs.

**Detects:**
- Compromised credentials.
- Unauthorized cryptocurrency mining.
- Malware activity.
- Unusual login patterns.
- Suspicious network traffic.

**Remember:** GuardDuty = Detects threats and suspicious activities.

## 1.3 Amazon Inspector
**Definition:** Amazon Inspector is an automated vulnerability management service that continuously scans AWS workloads for software vulnerabilities and unintended network exposure.

**Key Features:**
- Scans EC2 instances.
- Scans container images.
- Identifies software vulnerabilities.
- Detects network exposure.

**Remember:** Inspector = Finds vulnerabilities.

## 1.4 AWS Shield
**Definition:** AWS Shield is a managed DDoS protection service that protects AWS applications and resources against Distributed Denial of Service attacks.

**Types:**

| Feature | Shield Standard | Shield Advanced |
|---|---|---|
| Cost | Free | Paid |
| Protection | Basic DDoS protection | Enhanced DDoS protection |
| Monitoring | Automatic | Advanced monitoring |
| Support | Standard AWS support | 24/7 Shield Response Team (SRT) access |
| Integration | AWS services | AWS WAF and other services |

- **Shield Standard:** Automatically protects supported AWS services against common DDoS attacks.
- **Shield Advanced:** Provides enhanced protection, attack visibility, cost protection, and access to specialized response support.

**Remember:** Shield = Protects against DDoS attacks.

---

**2. AWS Services for Capturing Logs**

| AWS Service | Easy Definition |
|---|---|
| AWS CloudTrail | Records API calls and user activities across AWS accounts. |
| Amazon CloudWatch Logs | Collects and monitors logs from AWS resources and applications. |
| AWS X-Ray | Traces requests across distributed applications to identify performance issues. |
| VPC Flow Logs | Captures information about IP traffic flowing through a VPC. |
| AWS Config | Tracks configuration changes and checks resource compliance. |
| AWS Security Hub | Collects security findings from multiple AWS services. |
| Amazon S3 Server Access Logs | Records requests made to objects stored in S3 buckets. |
| AWS Lambda Logs | Captures Lambda function execution logs, typically through CloudWatch Logs. |

**Easy memorization:**
- CloudTrail = Who did what?
- CloudWatch = What is happening?
- X-Ray = Where is the application slow?
- VPC Flow Logs = What network traffic is flowing?
- Config = What configuration changed?
- Security Hub = What security problems exist?
- S3 Logs = Who accessed my bucket?
- Lambda Logs = What happened during function execution?

## AWS X-Ray: 
Traces requests across distributed applications to identify performance issues.

## AWS CloudWatch (Metrics, Alarms, Dashboards)
**CloudWatch monitors everything in real-time and enables centralized logging, automatically collects metrics from EC2, CPU, Lambda invocations, RDS connections.**

Terms:
- **Monitoring**: **Tracking known metrics (CPU usage, memory, disk space) against preset thresholds**. e.g., CPU at 75% at 10:00 AM
- **Observability**: **Proactive and investigative**. It is a system property built from collected telemetry data—specifically logs, metrics, and traces (the three pillars) e.g., **checking why the metrics went higher**.

**Metrics is measurement over time.** 
Types of Metrics:
- **Standard metrics**: AWS services send automatically (free, 5-min intervals)
- **Custom metrics**: You send application-specific data using API (e.g., user logins)

Namespace: Groups metrics by service (AWS/EC2, AWS/Lambda, AWS/RDS)

Click on a running EC2 Instance> Monitoring, Manage detailed monitoring, Enable Detailed monitoring and Confirm.

View Specific Metrics
CloudWatch> Metrics, All metrics, EC2 to check specific EC2 metrics.

**CloudWatch Alarms** (Automated Alerts)
**Alarm monitors one metric, Triggers action when threshold breached**.

1. Three states: 0K (normal), ALARM (threshold exceeded), INSUFFICIENT_DATA
2. Threshold types: Static (CPU > 80%) or Anomaly detection (Al-based)
3. Actions: Send notification (SNS), Auto-scale resources, Stop/Terminate instance
4. Evaluation: Choose how many periods must breach before alarming
 

---

**3. AWS Audit and Compliance Services**

## 3.1 AWS CloudTrail
**Definition:** AWS CloudTrail records user activities and API calls made through the AWS Management Console, CLI, and SDKs.

**Uses:**
- Security auditing.
- Tracking user activities.
- Monitoring API usage.
- Troubleshooting operational issues.
- Compliance monitoring.

**Remember:** CloudTrail = Audit trail of AWS activities.

## 3.2 AWS Config
**Definition:** AWS Config continuously monitors and records changes in AWS resource configurations to help maintain security and compliance.

**Key Features:**
- Configuration tracking.
- Compliance validation.
- Continuous monitoring.
- Automated remediation.
- Audit and reporting.

**Remember:** Config = Tracks configuration changes.

## 3.3 AWS Audit Manager
**Definition:** AWS Audit Manager helps organizations continuously collect and organize evidence to simplify audits and demonstrate compliance.

**Key Features:**
1. Prebuilt and custom compliance frameworks.
2. Automated evidence collection.
3. Centralized evidence management.
4. Compliance monitoring.
5. Audit-ready reports.

**Remember:** Audit Manager = Collects evidence for audits.

---

**4. AWS Encryption and Key Management**

## 4.1 AWS KMS (Key Management Service)
**Definition:** AWS KMS is a managed service that allows you to create, manage, and control cryptographic keys that protect your data through encryption. KMS manages those keys safely.

**Uses:**
- Encrypting data.
- Managing encryption keys.
- Controlling access to keys.
- Integrating with AWS services.

**Remember:** KMS = Manages encryption keys.

## 4.2 AWS CloudHSM
**Definition:** AWS CloudHSM provides dedicated hardware security modules (HSMs) to generate and manage cryptographic keys with greater control.

**Remember:** CloudHSM = Dedicated hardware for cryptographic keys.

## 4.3 AWS Encryption SDK
**Definition:** AWS Encryption SDK is a client-side encryption library that helps developers encrypt and decrypt data within their applications.

**Remember:** Encryption SDK = Encrypt data before sending it to AWS.

## 4.4 AWS Certificate Manager (ACM)
**Definition:** AWS Certificate Manager manages(provisioning, managing, and deploying) SSL/TLS certificates to secure network communication.

**Remember:** ACM = Manages SSL/TLS certificates.

## 4.5 AWS Secrets Manager
**Definition:** AWS Secrets Manager securely stores, retrieves, and automatically rotates sensitive information such as database passwords and API keys.

**Remember:** Secrets Manager = Protects passwords and secrets.

**Encryption Services – Quick Comparison**

| Service | Main Purpose |
|---|---|
| AWS KMS | Manage encryption keys. |
| AWS CloudHSM | Dedicated hardware-based key management. |
| AWS Encryption SDK | Client-side data encryption. |
| AWS Certificate Manager | Manage SSL/TLS certificates. |
| AWS Secrets Manager | Store and rotate passwords and secrets. |
| SSE-C | S3 server-side encryption using customer-provided encryption keys. |

---

## Identity and Access Management (IAM)

**AWS IAM**
AWS Identity and Access Management (IAM) controls who can access AWS resources and what actions they can perform.

**Remember:** IAM = Who can access what?

**IAM Guidelines & Best Practices:**
- Don't use the root account except for AWS account setup
- One physical user = One AWS user
- Assign users to groups and assign permissions to groups
- Create a strong password policy
- Use and enforce the use of Multi Factor Authentication (MFA)
- Create and use Roles for giving permissions to AWS services
- Use Access Keys for Programmatic Access (CLI / SDK)
- Audit permissions of your account using IAM Credentials Report & IAM Access Advisor
- Never Share IAM users and Access Advisors

**Shared Responsibility Model for IAM:**
AWS Responsible for:
- Infrastructure (global network security)
- Configuration and vulnerability analysis
- Compliance validation
User Responsible for:
- Users, Groups, Roles, Policies management and monitoring
- Enable MFA on all accounts
- Rotate all your keys often Use IAM tools to apply appropriate permissions
- Analyze access patterns & review ermissions
- Data protection
- Application security
- Identity & access management (IAM)
- Configuration management
- Patch management
- Monitoring & logging

<img width="1233" height="593" alt="Screenshot 2026-03-23 225741" src="https://github.com/user-attachments/assets/494f9eab-47e6-4a89-88c7-c4f77c187e3f" />

**Best Use:**
**Users and Groups:**
- Root account created by default, shouldn't be used or shared
- Users are people within your organization, and can be grouped
- Groups only contain users, not other groups
- Users don't have to belong to a group, and user can belong to multiple group

**IAM Permissions:**
- Users and Groups can be assigned a JSON documents called policies
- These policies define the permissions of the users
- In AWS you apply the least privilege principle: don't give more permissions than a user needs
**Principal = "Who is allowed to access/use this function?"**

**Multi-Session Support**
It is used to **login to different accounts simultaniously on same window** of a browser.

**IAM Users**
**Definition:** An IAM user is an identity created within an AWS account for a person or application that requires AWS access.

**Example:** Creating an IAM user for a developer.

**IAM Groups**
**Definition:** IAM groups allow administrators to organize users based on their roles and assign permissions to multiple users together.

**Common Groups:**

| Group | Permission |
|---|---|
| Administrator | Full AWS access. |
| Power Users | Broad AWS access, but generally no IAM administration. |
| ReadOnly/Auditor | Can view resources but cannot modify them. |

**Remember:** Groups = Manage permissions for multiple users.

**IAM Roles**
**Definition:** An IAM role is an identity with specific permissions that trusted users, applications, or AWS services can temporarily assume.

**Example:** An EC2 instance assumes an IAM role to access an S3 bucket without storing permanent access keys.

**Remember:** Role = Temporary AWS permissions.

**Creating a Role**
```
IAM> Roles> Create Role>AWS Service> Select Service> Next> Attach Policy> Next> Name Role> Create Role
```

**Attaching a Role to a Instance**
```
Select the instance Actions> Security> Modify> Select the Role and Update IAM role
```

**IAM Policies**
**Definition:** IAM policies are JSON documents that define which AWS actions are allowed or denied.
- Inline Policies: Policies for a Single user.
- Group Policies: Policies for users of a perticular group
**Example:** Allowing a user to read objects from an S3 bucket but not delete them.

**Remember:** Policy = Rules of access.

**IAM Access Analyzer**
**Definition:** IAM Access Analyzer identifies unintended resource sharing and unused permissions to help maintain least-privilege access.

**Remember:** Access Analyzer = Finds unnecessary access.

**IAM Identity Center (AWS SSO)**
**Definition:** IAM Identity Center provides centralized single sign-on (SSO) access to multiple AWS accounts and business applications.

**Remember:** Identity Center = One login for multiple AWS accounts and applications.

**IAM vs IAM Identity Center**

| IAM | IAM Identity Center |
|---|---|
| Manages identities and permissions within AWS accounts. | Centrally manages workforce access across multiple AWS accounts. |
| Supports IAM users, groups, and roles. | Supports centralized SSO. |
| Commonly used for AWS resource access management. | Commonly used for employee access management. |

**IAM Password Policy** (IAM>Account Settings>Edit Password Policy)
- Strong passwords = higher security for your account
- In AWS, you can setup a password policy:
    - Set a minimum password length
    - Require specific character types:
      - including uppercase letters
      - lowercase letters
      - numbers
      - non-alphanumeric characters
    - Allow all IAM users to change their own passwords
    - Require users to change their password after some time (password expiration)
    - Prevent password re-use

**Multi Factor Authentication MFA** (IAM>Security Credentials)
- Users who have root access to your account and can possibly change configurations or delete resources in your AWS account.To be safe you want to protect your Root Accounts and IAM users, Use MFA = password you know + security device you own. Main benefit of MFA: if a password is stolen or hacked. the account is not compromised
- MFA Device Options in AWS: Virtual MFA Device(Authy,Google Authenticator), Universal 2nd Factor (U2F) Security Key, Hardware Key Fob MFA Device.

**IAM Security Tools**
- IAM Credentials Report (account-level)
    - a report that lists all your account's users and the status of their various credentials

- IAM Access Advisor (user-level)
    - Access advisor shows the service permissions granted to a user and when those services were last accessed.
    - You can use this information to revise your policies.

**Creating a Credential Report**
```
IAM> Credential Report> Download Credential Report>
```

**Creating IAM Access Advisor**
```
IAM> users> username> Access Advisor
```
Summary chart for **AWS IAM**:

| Aspect / Feature | What It Means / Does | Key Detail or Rule |
| --- | --- | --- |
| **Service Scope** | Global identity & access control | Enforces authentication & authorization + **Least Privilege** |
| **Root User** | Account owner identity | Lock down, enable MFA, avoid daily use |
| **IAM Users & Groups** | Users = people/apps; Groups = collections of users | Groups **cannot** be nested inside other groups |
| **IAM Roles** | Temporary credentials for services/apps/federation | No static password/keys; used by EC2, Lambda, CloudFormation |
| **Principal** | Entity making a request or allowed access | User, role, service, or federated identity |
| **Policies (JSON)** | Define `Effect`, `Principal`, `Action`, `Resource`, `Condition` | **Explicit `Deny` always overrides `Allow**` |
| **Policy Types** | **Managed** (AWS/Customer reusable) vs. **Inline** (1-to-1 with identity) | Inline policies are deleted with the user/group/role |
| **Multi-Session Support** | Sign in to multiple AWS identities/accounts at once | Works within the **same browser window** |
| **Password Policy** | Rules for IAM user passwords | Length, character types, expiry, reuse block, self-change |
| **MFA** | Password + 2nd factor | Virtual app (Google Authenticator/Authy), U2F key, or hardware fob |
| **Access Methods** | **Console** (pass + MFA), **CLI** (access keys/STS), **SDK** (code/Boto3), **CloudShell** (browser CLI) | CLI is built on the Python SDK; CloudShell runs in-browser |
| **CLI Setup & Check** | `aws --version` → `aws configure` → `aws iam list-users` | Access Key ID = username; Secret Access Key = password |
| **Role Attachment** | Create role (`IAM` → `Roles`) & attach (`EC2` → `Actions` → `Security` → `Modify IAM role`) | Needs `iam:PassRole` when passing roles to services |
| **Credentials Report** | **Account-level** audit of users & credential status | Shows passwords, MFA status, access key age/rotation |
| **Access Advisor** | **Principal-level** view of granted vs. last-used services | Helps remove unused permissions over time |

---

# 6. AWS Authentication and Access Security

**AWS Root Account**
**Definition:** The AWS root user is the original identity created when an AWS account is registered and has complete access to that account.

**Important Root Account Activities:**
- Changing account settings.
- Selecting or changing support plans.
- Closing an AWS account.
- Modifying root user MFA.
- Restoring certain IAM permissions.
- Managing consolidated billing.
- Performing certain account-level operations.

**Security Best Practices:**
- Enable MFA.
- Never use the root account for daily activities.
- Avoid creating root access keys.
- Use IAM users or roles for regular administration.

**Remember:** Root Account = Complete control over an AWS account.

**Password Policy**
**Definition:** An IAM password policy defines rules that users must follow when creating or changing their passwords.

**Common Rules:**
- Minimum password length.
- Uppercase and lowercase letters.
- Numbers and special characters.
- Password expiration, if configured.
- Password reuse restrictions.

**Remember:** Password Policy = Rules for strong passwords.

**Security Token Service (STS)**
**Definition:** AWS Security Token Service (STS) generates temporary security credentials that allow users and applications to access AWS resources.

**Remember:** STS = Temporary security credentials.

**AWS Access Keys**
**Definition:** AWS Access Keys are credentials used to authenticate programmatic requests to AWS through the CLI, SDKs, and APIs.

**Two Components:**
1. Access Key ID – Identifies the access key.
2. Secret Access Key – Secret used to sign requests.

**Remember:** Access Keys = Credentials for programmatic AWS access.

**AWS Multi-Factor Authentication (MFA)**
**Definition:** MFA adds an additional authentication layer by requiring users to provide another verification method besides their password.

**AWS MFA Options:**

| Type | Easy Explanation |
|---|---|
| Passkeys | Passwordless authentication using biometrics or device PIN. |
| Security Keys | Physical FIDO-compatible authentication devices. |
| Virtual Authenticator Apps | Mobile apps generating temporary OTP codes. |
| Hardware Tokens | Physical devices generating OTP codes. |

**Remember:** MFA = Password + Additional verification.

**Passkeys**
**Definition:** Passkeys are passwordless authentication credentials based on FIDO standards that use biometrics or a device PIN for secure sign-in.

**Key Benefits:**
- Phishing-resistant authentication.
- No traditional password required.
- Uses fingerprint, face recognition, or device PIN.

**Remember:** Passkeys = Secure login without passwords.

---

# 7. AWS Access Management Concepts

**Identity-Based Policies**
**Definition:** Identity-based policies are attached to IAM users, groups, or roles to define what actions they can perform on AWS resources.

**Example:** Allowing an IAM user to access an S3 bucket.

**Resource-Based Policies**
**Definition:** Resource-based policies are attached directly to AWS resources and define who can access those resources and what actions they can perform.

**Example:** An S3 bucket policy allowing another AWS account to access the bucket.

**Difference:**

| Identity-Based Policy | Resource-Based Policy |
|---|---|
| Attached to IAM identities. | Attached to AWS resources. |
| Defines what an identity can do. | Defines who can access a resource. |
| Example: IAM user policy. | Example: S3 bucket policy. |

**Cross-Account Roles**
**Definition:** Cross-account roles allow users or services from one AWS account to access resources in another AWS account without creating separate IAM users in both accounts.

**Remember:** Cross-account role = Access another AWS account securely.

**Least Privilege Principle**
**Definition:** The principle of least privilege means giving users and services only the minimum permissions required to perform their tasks.

**Example:** A developer who only needs to view S3 files should not receive permission to delete buckets.

**Remember:** Least Privilege = Only the permissions you need.

# AWS CloudFormation
**Definition:** AWS CloudFormation is an Infrastructure as Code (IaC) service that creates and manages AWS resources using using JSON or YAML templates.
<img width="1196" height="575" alt="Screenshot 2026-11-26 222445" src="https://github.com/user-attachments/assets/93e129fb-e003-4570-be23-3f1d1bd3686d" />


**Security Benefits:**
- Defines infrastructure consistently.
- Supports controlled resource creation.
- Works with IAM permissions to restrict deployment activities.
- Helps maintain standardized security configurations.

**Remember:** CloudFormation = Create AWS infrastructure using code.

---

# 8. AWS Systems Manager and Configuration Management

## AWS Systems Manager (SSM)
**Definition:** AWS Systems Manager is a centralized service for managing, monitoring, and automating operational tasks across AWS, on-premises, and supported multicloud resources.

**Uses:**
- Remote server management.
- Patch management.
- Automation.
- Monitoring system configurations.
- Managing EC2 instances.

**Remember:** Systems Manager = Manage servers from one place.

**Systems Manager Parameter Store**
**Definition:** Parameter Store is a centralized service for storing configuration data and secrets in a hierarchical structure.

**Features:**
- Stores configuration values.
- Supports plain-text and encrypted parameters.
- Integrates with AWS KMS.
- Supports secure retrieval of parameters.

**Remember:** Parameter Store = Stores configuration values and secrets.

**Parameter Store vs Secrets Manager**

| Parameter Store | Secrets Manager |
|---|---|
| Stores configuration data and secrets. | Primarily stores sensitive secrets. |
| Supports plain-text and encrypted values. | Provides managed secret storage. |
| Does not provide built-in automatic secret rotation for all parameters. | Supports automatic secret rotation through configured integrations. |
| Offers Standard and Advanced parameter tiers. | Designed for sensitive credential lifecycle management. |

---

**Important AWS Security Concepts – Last-Minute Revision**

| AWS Service / Concept | One-Line Definition |
|---|---|
| Security Hub | Centralized security findings and posture management. |
| GuardDuty | Detects suspicious activities and threats. |
| Inspector | Scans for vulnerabilities. |
| Shield | Protects against DDoS attacks. |
| CloudTrail | Records API calls and user activities. |
| CloudWatch | Monitors logs and metrics. |
| X-Ray | Traces application requests. |
| VPC Flow Logs | Records network traffic information. |
| AWS Config | Tracks resource configuration changes. |
| Audit Manager | Collects evidence for compliance audits. |
| KMS | Manages encryption keys. |
| CloudHSM | Provides dedicated hardware security modules. |
| Encryption SDK | Performs client-side encryption. |
| Certificate Manager | Manages SSL/TLS certificates. |
| Secrets Manager | Stores and rotates sensitive credentials. |
| IAM | Controls access to AWS resources. |
| IAM User | Identity for a person or application. |
| IAM Group | Organizes users and permissions. |
| IAM Role | Provides temporary permissions. |
| IAM Policy | Defines access permissions. |
| Access Analyzer | Identifies unintended access. |
| Identity Center | Provides centralized SSO. |
| STS | Generates temporary credentials. |
| MFA | Adds another authentication layer. |
| Passkeys | Provides passwordless authentication. |
| Access Keys | Authenticate programmatic AWS requests. |
| Systems Manager | Manages and automates AWS operations. |
| Parameter Store | Stores configuration values and secrets. |
| CloudFormation | Creates infrastructure using code. |
| Root Account | Has complete account-level access. |

**Five Important Security Principles to Remember**

1. **Least Privilege:** Give only the minimum permissions required.
2. **Defense in Depth:** Use multiple layers of security instead of relying on one.
3. **Encryption at Rest:** Protect stored data using encryption.
4. **Encryption in Transit:** Protect data while travelling across networks using TLS.
5. **Continuous Monitoring:** Continuously monitor AWS resources to detect suspicious activities.

---

**Quick Memory Trick: AWS Security Services**

Remember these five groups:

| Group | Services | Purpose |
|---|---|---|
| Threat Detection | GuardDuty, Inspector, Security Hub | Detect and investigate threats. |
| Protection | Shield, WAF | Protect applications and networks. |
| Monitoring & Logging | CloudTrail, CloudWatch, X-Ray, VPC Flow Logs | Record and monitor activities. |
| Identity & Access | IAM, STS, Identity Center, MFA | Control who gets access. |
| Encryption & Secrets | KMS, CloudHSM, Secrets Manager, ACM | Protect data and credentials. |

---

# AWS Firewall & Network Security Notes

AWS uses a **defense-in-depth** model rather than a single firewall product, placing controls across network layers, subnets, instances, and web applications.

**1. Network Access Control Lists (NACLs)**

* **Scope & Layer:** Subnet-level firewall inside a VPC operating at **Layers 3/4** (IPs, ports, protocols).
* **State & Rules:** **Stateless** (return traffic must be explicitly permitted) and supports both **Allow** and **Deny** rules.
* **Evaluation Order:** Rules are evaluated in ascending numerical order (lowest rule number first), stopping at the **first match**. A `*` (catch-all) rule at the end denies unmatched traffic.
* **Association:** Each subnet maps to **one and only one** NACL, though multiple subnets can share the same NACL. Default NACLs allow all traffic; custom NACLs deny all traffic until rules are added.

**2. Security Groups (SGs)**
Acts as a virtual firewall for individual EC2 instance it control how traffic is allowed into or out of our EC2 Instances. 
* **Scope & Layer:** Instance/resource-level virtual firewall operating at **Layers 3/4**, enforced at the hypervisor level on Elastic Network Interfaces (`eth0` and additional ENIs).
* **State & Rules:** **Stateful** (allowed inbound/outbound connection state is tracked automatically so return traffic is permitted) and **"Allow only"**—there are **no explicit deny rules**.
* **Evaluation Order:** All applicable rules are evaluated before deciding whether to allow traffic.
* **Key Advantage:** Can reference other **Security Group IDs** as sources/destinations (ideal for dynamic auto-scaling tiers like web → app → database) rather than static IP CIDRs.
* EC2> Network Security> Secrity Groups

**They regulate:**
- Access to Ports
- Authorised IP ranges — IPv4 and IPv6
- Control of inbound network (from other to the instance)
- Control of outbound network (from the instance to other)
- Can be attached to multiple instances

**Good to Know Security Groups:**
- Locked down to a region /VPC combination
- Does live "outside" the EC2 — if traffic is blocked the EC2 instance won't see it
- It's good to maintain one separate security group for SSH access
- All inbound traffic is blocked by default
- All outbound traffic is authorised by default
- A new security group is created everytime we create a new EC2 Instance
- 0.0.0.0/0 means anywhere

## AWS Network Firewall

* **Scope & Layer:** Managed **VPC-level** stateful network firewall and **Intrusion Detection and Prevention System (IDS/IPS)** deployed via firewall endpoints in dedicated subnets.
* **Key Capabilities:**
* Supports both **stateless** and **stateful** rule groups (including Suricata-compatible IPS rules).
* Performs **domain/FQDN/SNI filtering** and **TLS inspection** (decrypting and re-encrypting HTTPS traffic for deeper inspection).
* Useful for filtering east-west traffic between VPCs/subnets and north-south egress/ingress traffic.
<img width="1196" height="557" alt="Screenshot 2026-11-25 110139" src="https://github.com/user-attachments/assets/1f7f7e1b-9495-498a-9316-3c348a3930c1" />


## AWS WAF (Web Application Firewall)

* **Scope & Layer:** Protects **Layer 7 (HTTP/HTTPS)** web traffic on resources such as **Application Load Balancers (ALBs)**, **Amazon CloudFront**, **API Gateway**, and **AWS AppSync**.
* **What It Inspects:** Deep packet/request inspection to mitigate **SQL injection (SQLi)**, **cross-site scripting (XSS)**, request smuggling/forgeries, bots, and volumetric/HTTP flood patterns (often paired with **AWS Shield** for DDoS protection).
* **Matching Conditions:** IPv4/IPv6 addresses, originating countries (geo-match), headers/cookies/query strings/body, string or regex patterns, request size constraints, and managed rule groups (including SQLi and XSS rules).
<img width="1846" height="831" alt="Screenshot 2026-11-25 105603" src="https://github.com/user-attachments/assets/235c40db-ed44-48a1-b8c9-99559088a062" />


## AWS Firewall Manager

* **Role:** Central policy management service built on **AWS Organizations** that enforces firewall rules consistently across multiple AWS accounts and VPCs.
* **What It Manages:** Common Security Group baselines, **AWS WAF** policies, **AWS Network Firewall** policies, **AWS Shield Advanced** protections, and VPC security controls from a delegated administrator account.

---

## AWS Backup:
Fully managed backup service that centralizes and automates data protection across AWS services and hybrid workloads.

## AWS Elastic Disaster Recovery (DRS):
A scalable, cost-effective disaster recovery service that minimizes downtime and data loss for on-premises and cloud-based applications.
<img width="833" height="418" alt="Screenshot 2026-12-02 001610" src="https://github.com/user-attachments/assets/35bf2277-4379-49e5-bc9e-5e72632d7b6e" />


## Amazon Connect: 
Amazon Connect is a cloud-based contact center solution that enables businesses to deploy a scalable, omnichannel customer support system in minutes. It allows organizations to onboard agents quickly and efficiently, ensuring immediate customer assistance.
**Features and Benefits:**
- Omnichannel communication: voice, chat, SMS, email, and video interactions.
- Al/ML-powered automation
- Drag-and-drop workflow designer
- Advanced analytics and insights
- High-quality audio and video
- Global telephony coverage
<img width="1165" height="500" alt="Screenshot 2026-12-06 100445" src="https://github.com/user-attachments/assets/b8cdca5b-3ea2-4aa2-a8e6-e77abc92a609" />


# Customer engagement services:
AWS Activate for Startups: support program designed to help early-stage startups build, launch, and scale on the cloud.

## AWS Professional Services: 
A global team of experts that helps organizations achieve their desired business outcomes by adopting and optimizing their use of the AWS Cloud.

## AWS Solutions Architects:
professionals who design and implement scalable, cost-effective, and secure cloud architectures using AWS services.

## AWS Partner Network (APN):
A global community of over 140,000 partners across more than 200 countries and territories that leverages AWS technologies, programs, and expertise to build and deliver customer solutions. They help customers design, architect, migrate, and
manage their workloads on AWS.

## AWS Support Center:
your central hub for managing support cases, accessing documentation, and getting help with your AWS account.

## AWS Whitepapers:
authoritative technical documents published by AWS that provide in-depth guidance on cloud architecture, security, cost optimization, and best practices.

## AWS Blogs:
Official publications from Amazon Web Services that share insights, announcements, and technical guidance directly from AWS experts.

## AWS Documentation:
The official resource hub where users can find comprehensive guides, tutorials, API references, and code samples for all AWS services.

## AWS Trusted Advisor:
An online tool that inspects your AWS environment and gives you best-practice recommendations to cut costs, boost performance, tighten security, and increase resilience.

## AWS Health Dashboard:
the central place to monitor the real-time operational status of AWS services and see how outages, maintenance, or account notifications directly impact your specific cloud resources.
- AWS Health API is a RESTful web service that gives you programmatic access to the same service disruption, scheduled maintenance, and account notification data shown in the AWS Health Dashboard. personal and developer account can't use this Health Dashboard feature. SubscriptionRequiredException error the user tries to access this feature with personal and developer account.

## AWS Trust and Safety team:
Responsible for investigating and addressing reports of abuse involving AWS resources, such as spam, phishing, malware distribution, or hosting prohibited content.Customers can report suspected abuse through the AWS Trust and Safety Center.
**Workings:**
- Investigation process
- Abuse reporting
- Collaboration with law enforcement
- Customer guidance

## AWS Marketplace:
A curated digital catalog where organizations can find, test, buy, and deploy third-party software, data sets, and professional services that run on Amazon Web Services.

## AWS Partner Central:
A hub where AWS Partners manage their relationship with Amazon Web Services
**Pricing**
- Compute: Pay for compute time
- Storage: Pay for data stored in the Cloud
- Data transfer OUT of the Cloud: is charged, Data transfer IN is free

## AWS Managed Services (AMS): 
an ongoing operational service where AWS engineers manage and maintain your cloud infrastructure on your behalf. Rather than building a full internal DevOps or CloudOps team, organizations use AMS to handle day-to-day tasks like monitoring, patching, backups, security guardrails, and incident response.

## AWS Support: 
technical support and proactive cloud guidance program, combining 24/7 access to Cloud Support Engineers, automated health checks, and AI-powered troubleshooting to help you build, optimize, and operate workloads on AWS.

**Quick Comparison**

| Service | Primary Scope | Stateful / Stateless | Rule Types | Best For |
| --- | --- | --- | --- | --- |
| **NACL** | Subnet (VPC) | Stateless | Allow & Deny (numbered) | Subnet boundary blocks & explicit IP denies |
| **Security Group** | ENI / Instance | Stateful | Allow only | Fine-grained port/SG-to-SG instance access |
| **Network Firewall** | VPC (via endpoints) | Both (stateless + stateful) | Pass, Drop, Alert, Reject (Suricata / domains) | VPC IDS/IPS, domain filtering, TLS inspection |
| **AWS WAF** | HTTP/S apps (ALB, CloudFront, API GW) | HTTP request/session context | Allow, Block, Count, Captcha, Challenge | SQLi, XSS, web exploits, API & bot protection |
| **Firewall Manager** | Multi-account (AWS Organizations) | Policy orchestration layer | Central compliance policies | Enforcing standards across many accounts |

## AWS Trusted Advisor:
An automated cloud optimization tool that evaluates your AWS environment against best practices and recommends improvements. It does not modify resources directly, instead surfacing actionable insights and status indicators (such as no problem detected, recommended investigation, or recommended action).

## AWS Health Dashboard: 
Central hub for monitoring the real-time operational status of AWS services and receiving personalized alerts about your cloud resources. It is helpful during outages or maintenance events when verifying whether connectivity issues stem from an AWS service event.

## AWS Security Center: 
It is not an official AWS service, but AWS provides a comprehensive set of security tools and best practices to protect cloud environments.

## AWS re:Post: 
A cloud knowledge service designed to assist builders in overcoming technical challenges.

## AWS Knowledge Center: 
A resource hub that provides answers to frequently asked questions from AWS customers.

## AWS Security Blog:
An official AWS resource that provides insights, best practices, and technical guidance on cloud security

## Amazon CloudFront (CDN):
A global **Content Delivery Network** that caches static and dynamic web content (images, videos, APIs, scripts) at edge locations worldwide so users get fast, low-latency delivery closer to them.
<img width="1167" height="566" alt="Screenshot 2026-11-29 114236" src="https://github.com/user-attachments/assets/aacba73c-e6f3-41dc-9ff7-7c6a6ea15c17" />


## Amazon Cognito: 
An **identity and user-management service** that handles sign-up, sign-in, access control, and social/enterprise login (like Google or SAML) for web and mobile apps.

## AWS Direct Connect:
A **dedicated, private physical network connection** from an on-premises data center to AWS that bypasses the public internet for more consistent bandwidth and lower latency.
<img width="1840" height="898" alt="Screenshot 2026-11-26 233105" src="https://github.com/user-attachments/assets/03285d44-e2b4-4831-bb9a-8b933aca99c2" />


## Amazon Kinesis:
A **real-time streaming data service** used to collect, buffer, and process high-throughput data streams (like logs, clickstreams, or IoT telemetry) as they arrive, analyze real-time, streaming data to gain timely insights and react quickly to new information.
**Use Cases:**
- Fraud detection
- Real-time data processing
- Clickstream Anallytics (User behavious analysis)
- IoT data streaming
- ML model training

## AWS Resource Access Manager (AWS RAM): 
A free AWS service that lets you securely share your AWS resources across multiple AWS accounts, within an AWS Organization or Organizational Units (OUs), or with specific IAM roles and users.
<img width="1170" height="516" alt="Screenshot 2026-11-29 104612" src="https://github.com/user-attachments/assets/0350fcc1-6519-41a0-83cf-61d4829d205e" />


# Automation:
## Amazon Lightsail: 
A simplified cloud computing service designed to help users quickly deploy and manage applications and websites

Key Lightsail Features
- Easy-to-use instances
- Managed databases
- Container services
- Load balancers
- Block & object storage
- Integrated Firewall


# ML and AI

AI is a **technology that simulates human intelligence to solve problems.**
Al Applications:
- **Natural language processing (NLP)**: understand, interpret, and produce human language.
- **Computer vision**: deduce and make decisions based on visual inputs, like images and videos.
- **Predictive analytics**: examine data to predict future trends and behaviors.
- **Automation**: automate repetitive tasks, thereby improving efficiency and reducing human error.

ML is a type of artificial intelligence that performs data analysis tasks without explicit instructions or programming.

Deep Learning a method in AI that teaches computers to process data in a way that is inspired by the human brain. Deep learning models can recognize complex patterns from pictures, text, sounds, and other data to produce accurate insights and predictions. automates tasks that require human intelligence.

Generative Al is an advanced form of artificial intelligence designed to generate original content across various formats, such as text, images, videos, and music

**Services:**
## Amazon SageMaker: 
an AWS platform for data, analytics, and AI/machine learning that helps teams build, train, fine-tune, and deploy ML and generative AI models with a fully managed infrastructure.

**Amazon SageMaker Jumpstart**: 
Pre built ml solutions that you can deploy in just one or a few clicks. Use cases article summarization or generate images. Browse and experiment with foundational models before choosing a model for deployment. access and try public and proprietary model and customize and integrate them on your gen AI application.

## Amazon Bedrock: 
fully managed AWS service allows customers to build and scale generative Al applications and agents like Chatgpt. wide selection of high-performing foundation models from leading Al providers through a single API, with built-in tools for customization, security, and responsible AI.

## Amazon Redshift:
A fully managed, petabyte-scale cloud data warehouse service in AWS designed for fast business intelligence (BI) and large-scale data analytics using standard SQL.

## Amazon Lex (Chatbots)
A fully managed Al service with cutting-edge natural language models for designing, constructing, testing, and releasing conversational interfaces in applications and mobile apps.
<img width="1203" height="501" alt="Screenshot 2026-12-02 090315" src="https://github.com/user-attachments/assets/84385c89-0910-4c7d-8dd7-9638b9f9b006" />


## Amazon Kendra:
Intelligent search for websites and applications powered by ML.
**Use Cases:**
Deploy a fine-tuned and cohesive search experience across multiple structured and unstructured content sources.
Use natural language processing (NLP) to attain decidedly accurate answers without any ML experience
Provide ML-powered instant answers, FAQs, and document ranking using a fully managed service
<img width="1201" height="503" alt="Screenshot 2026-12-02 090634" src="https://github.com/user-attachments/assets/6e6d5af7-22fb-4e8d-8dee-c9f213e8cbea" />


# Developer Tool Services:
AWS AppConfig: A feature of AWS Systems Manager that enables dynamic application configuration without requiring full code deployments.

## AWS Cloud9: 
AWS Cloud9 is a cloud-based integrated development environment (IDE) that enables DevOps professionals to construct, run, and debug the code with only a browser.

## AWS CloudShell: 
AWS CloudShell is a browser-based shell environment that allows users to run AWS CLI commands and manage cloud resources without installing local tools.

## AWS CodeArtifact: 
A managed artifact repository service that lets you securely store, publish, and share software packages.

## AWS CodeBuild: 
A fully-managed continuous integration service that compiles source code, runs tests, and produces ready-to-deploy software.

## AWS CodeCommit: 
A managed source control service that makes it easier to securely host highly scalable private Git repositories.

## AWS CodeDeploy: 
A fully-managed deployment service that automates software deployments to various compute services, such as EC2.
<img width="1144" height="503" alt="Screenshot 2026-12-06 104150" src="https://github.com/user-attachments/assets/aaf2b76e-95ee-421f-b86e-4ccaff1ecd41" />


## AWS CodePipeline: 
A fully managed continuous delivery service that automates release pipelines for fast and reliable application and infrastructure updates.

## AWS CodeStar: 
Enables rapid developing, building, and deploying applications with a unified user interface.

## AWS x-Ray: 
Offers a complete view of requests as they travel through the application and filters visual data across payloads, functions, traces, services, APIs, and more.

<img width="897" height="429" alt="Screenshot 2026-12-06 104924" src="https://github.com/user-attachments/assets/49d225d8-3be3-45d3-90f2-bf38a2d24247" />

# Frontend Web and Mobile Services:
## AWS Amplyfy:
A comprehensive development platform designed to streamline the creation, deployment, and hosting of full-stack applications for frontend web and mobile developers.
<img width="1195" height="535" alt="Screenshot 2026-12-06 115308" src="https://github.com/user-attachments/assets/aa7ef47b-56a3-437c-8b66-f563367e59f0" />


## AWS AppSync: 
AWS AppSync is a managed service that simplifies application development by providing serverless GraphQL and pub/sub APIs.
<img width="1200" height="588" alt="Screenshot 2026-12-06 120245" src="https://github.com/user-attachments/assets/71f86257-6f07-4dda-864b-05862376673a" />


## AWS IoT Core: 
AWS IoT Core enables seamless connectivity for billions of IoT devices, allowing them to transmit trillions of messages to AWS services without the need for infrastructure management.
<img width="1123" height="524" alt="Screenshot 2026-12-06 120947" src="https://github.com/user-attachments/assets/dd443a6b-74bd-4f41-9215-85c3465a5b54" />


## AWS IoT Greengrass: 
A powerful open-source edge runtime and cloud service designed for building, deploying, and managing intelligent device software.

# Amazon WorkSpaces:
A fully managed AWS service for streaming desktop applications and non-persistent virtual desktops to any web browser.

# Tools for managing cloud expenses:

## Billing and Cost Management: 
the central suite of tools inside the AWS Console used to view invoices, track real-time cloud spending, set budget alerts, and optimize infrastructure costs.

## AWS Billing Conductor:
A customizable billing service within AWS Billing and Cost Management that lets organizations and AWS Partners create a second, "pro forma" version of their monthly AWS billing data

**Tags:**
A tag is a label that a customer or AWS assigns to an AWS resource, Every tag is made up of a key and a value.

**Workings**
Customers must activate both types of tags separately before they can appear in AWS Cost Explorer or on a cost allocation report. After the tag is applied to AWS resources and the customer activates the tags in the Billing and Cost Management console. AWS then generates a cost allocation report as a comma-separated value (CSV) file with the usage and costs grouped by the active tags

Types:
- Cost Allocation Tags
- AWS-generated tags
- User-defined tags

## AWS Organizations:
Customers can centrally manage service control policies SCPs) across multiple accounts without using manual processes, SCP allows administrators to place guardrails on highly privileged principals with "deny" statements in JSON-managed security policies. It provide policy-based management
for multiple AWS accounts, including:
- Creating groups of accounts
- Automating account creation using console and application programming interfaces (APIs)
- Applying and managing policies for account groups.

<img width="1666" height="875" alt="Screenshot 2026-12-06 214821" src="https://github.com/user-attachments/assets/6214cec3-eba5-4a66-b2f8-75866381c3ec" />

---

**AWS Support Plans**
**Types of Account:**
- Personal Account(Personal/Developer/Business Plan)
- Business Account(Business/Enterprise On-Ramp/Enterprise Plan)

**Developer is recommended if you are experimenting or testing in AWS.**
- Business is the minimum recommended tier if you have production workloads in AWS.
- Enterprise On-Ramp is production or business critical.
- Enterprise Business or Mission critical

# Cheet Sheet
## AWS Quick Revision Cheat Sheet

### 1. Security, Identity & Compliance

* **Security Group:** Stateful firewall at the **instance level** (allow rules only; return traffic is automatically allowed).
* **NACL (Network ACL):** Stateless firewall at the **subnet level** (requires explicit inbound and outbound rules).
* **IAM Policy:** JSON document defining permissions (`Effect` section manages `Allow` or `Deny`). **Inline policies** are embedded directly into a single user, group, or role.
* **IAM Role:** Temporary identity with specific permissions assumed by trusted users, apps, or AWS services.
* **IAM Identity Center:** Single sign-on (SSO) for multiple AWS accounts and applications.
* **STS (Security Token Service):** Generates temporary security credentials for resource access.
* **Passkeys:** Secure, passwordless authentication.
* **CloudHSM:** Dedicated hardware security module for cryptographic keys.
* **AWS Encryption SDK:** Client-side encryption library to encrypt data before sending it to AWS.
* **Secrets Manager:** Protects, rotates, and manages passwords and database secrets.
* **GuardDuty:** Continuous threat detection monitoring AWS accounts, workloads, and logs.
* **Inspector:** Automated vulnerability management scanning AWS workloads continuously.
* **Shield:** Managed DDoS protection service.
* **Config:** Tracks, records, and evaluates AWS resource configurations over time.
* **CloudTrail:** Records account API activity and management events for auditing.
* **Audit Manager:** Automates evidence collection to simplify audits and compliance.
* **Artifact:** On-demand portal for AWS security and compliance reports.
* **Security Center:** Comprehensive set of security tools and best practices.
* **Trust and Safety Team:** Investigates and addresses reports of abuse involving AWS resources.

---

### 2. Networking & Content Delivery

* **Availability Zone (AZ):** One or more discrete data centers (each AWS Region has a minimum of 3 and maximum of 6 AZs).
* **Load Balancers:**
* **Application Load Balancer (ALB):** Layer 7 (HTTP/HTTPS traffic).
* **Network Load Balancer (NLB):** Layer 4 (TCP/UDP/TLS traffic; used for internal load balancing within the same network).
* **Classic Load Balancer (CLB):** Legacy load balancer for EC2.
* **Gateway Load Balancer (GLB):** Deploys and manages 3rd-party virtual network appliances.


* **AWS Global Accelerator:** Directs global user traffic over the AWS private network to healthy multi-region endpoints using static anycast IP addresses.
* **Transit Gateway:** Layer 3 virtual router connecting VPCs and on-premises networks.
* **Local Gateway (LGW):** Layer 3 virtual router connecting AWS Outposts rack subnets to an on-premises network.
* **AWS PrivateLink:** Secure, private, one-way connections between VPCs, AWS services, and on-premises networks.
* **CloudFront:** Content Delivery Network (CDN).

---

### 3. Compute, Containers & Scaling

* **EC2 Instance Store:** High-performance temporary hardware disk attached to EC2 (data is lost if the instance stops or terminates).
* **EC2 Image Builder:** Automates building, testing, and distributing AMIs.
* **AWS Fargate:** Serverless compute engine for running Docker containers.
* **AWS Batch:** Plans, schedules, and executes large-scale, asynchronous batch computing jobs.
* **Elastic Beanstalk:** Simplifies deployment and scaling of web applications and services.
* **Lightsail:** Easy-to-use virtual private servers to quickly deploy and manage apps and websites.
* **Auto Scaling:**
* **Auto-Scaling Group (ASG):** Manages EC2 fleet scaling; the *Maintain Current Level* option keeps a fixed number of instances running 24/7.
* **Launch Template:** Defines instance configuration parameters (used for predictive/automated scaling).
* **On-Demand:** Pay-as-you-go compute capacity.
* **Hybrid Cloud:**
* **AWS Local Zones:** Places compute/storage closer to end-users for single-digit millisecond latency.
* **AWS Outposts:** Brings native AWS infrastructure and services on-premises.



---

### 4. Storage & Data Exchange

* **S3 Express One Zone:** High-performance storage class delivering 100,000s requests/sec with single-digit millisecond latency (up to 10x faster and 50% lower request costs than S3 Standard).
* **S3 Storage Gateway:** Hybrid cloud bridge connecting on-premises environments with cloud storage.
* **EBS Magnetic Volumes:** Cost-effective block storage for infrequent access (~100 IOPS).
* **AWS Data Exchange:** Find, subscribe to, and use third-party data (e.g., climate risk datasets).

---

### 5. Application Integration & Event-Driven Architecture

* **Event Channels (SQS / Kinesis):** Transport and buffer events.
* **Amazon SQS:** Managed message queuing for decoupling microservices and serverless apps.
* **Amazon Kinesis:** Real-time streaming data processing.
* **Event Routers (EventBridge):** Intelligent hubs that filter and route events to specific targets.
* **Consumers (Lambda / Azure Functions):** Serverless workers executing logic on incoming events.
* **Simple Workflow Service (SWF):** Coordinates distributed tasks; the **Decider** schedules activity tasks and passes input data to activity workers.
* **AppSync:** Serverless GraphQL and pub/sub APIs.
* **AppConfig:** Dynamic application configuration updates without full code deployments.

---

### 6. Management, Governance & Cost Optimization

* **CloudFormation:** Infrastructure as Code (IaC) service for provisioning resources.
* **Systems Manager:** Centralized operations hub for managing, monitoring, and automating operational tasks across AWS, on-premises, and supported multicloud resources.
* **Parameter Store** holds configuration data and secrets.
* **AWS Organizations:** Standalone multi-account management service; sets up a **Management (Payer) Account** for consolidated billing.
* **Control Tower:** Automates setting up and governing a secure, multi-account AWS environment.
* **Migration Hub:** Centralizes tracking, resource grouping, and management of cloud migrations.
* **Trusted Advisor:** Online tool inspecting your AWS environment for cost, security, and performance best practices.
* **Tags:**
* **Cost Allocation Tags:** Track cloud costs in billing reports.
* **AWS-Generated Tags:** Automatically created by AWS.
* **User-Defined Tags:** Custom key-value pairs created by users.


* **Cloud Economics:** Reduces upfront capital expenditure (**Less CapEx**) and lowers Total Cost of Ownership (**Lesser TCO**); **Expenditure Awareness** tracks entity lifecycle costs.

<img width="1100" height="550" alt="Screenshot 2026-12-06 210618" src="https://github.com/user-attachments/assets/b9d7e0b1-e428-47d9-8f84-27e809ab1e56" />
<img width="1098" height="431" alt="Screenshot 2026-12-06 210636" src="https://github.com/user-attachments/assets/2ee6b3a8-f96f-4ac5-af52-4705ceba425c" />

---

### 7. Frameworks & Cloud Adoption

* **AWS Well-Architected Framework:** Evaluates cloud architecture pros/cons across **6 Pillars**:
1. **Operational Excellence**
2. **Security**
3. **Reliability**
4. **Performance Efficiency** *(supports adapting to compute changes)*
5. **Cost Optimization** *(continuous improvement over the lifecycle)*
6. **Sustainability**


* **AWS Cloud Adoption Framework (CAF) — 4 Phases:**
1. **Envision**
2. **Align**
3. **Launch**
4. **Scale**



---

### 8. Developer Tools & End-User Computing

* **Cloud9:** Browser-based cloud IDE to write, run, and debug code.
* **CodeArtifact:** Secure software package/artifact repository.
* **CodeBuild:** Continuous Integration (CI) service that compiles code and runs tests.
* **CodePipeline:** Continuous Delivery (CD) service automating release pipelines.
* **CodeStar:** Unified UI for developing, building, and deploying apps.
* **Amplify:** Full-stack web and mobile app development and hosting.
* **AWS X-Ray:** Distributed tracing for end-to-end visibility into application requests.
* **WorkSpaces:** Managed, cloud-based virtual desktops streamed to a browser/client.
* **AppStream 2.0:** Secure application streaming to a web browser.

---

### 9. AI, Machine Learning, IoT & Business Apps

* **SageMaker:** Fully managed service to build, train, fine-tune, and deploy ML/GenAI models.
* **Amazon Bedrock:** Build and scale generative AI applications and agents using foundation models.
* **Amazon Lex:** Conversational AI for building chatbots.
* **Amazon Kendra:** ML-powered intelligent enterprise search.
* **Amazon Polly:** Text-to-speech service.
* **Amazon Connect:** Omnichannel cloud contact center / customer support system.
* **Cognito:** User sign-up, sign-in, and access control (supports social/SAML login) for web/mobile apps.
* **IoT Core:** Connects billions of IoT devices to the cloud.
* **IoT Greengrass:** Extends cloud capabilities to local edge devices, building, deploying, and managing intelligent device software.

---

### 10. Support Plans & AWS Ecosystem

* **Support Tiers:**
* **AWS Support:** 24/7 access to Cloud Support Engineers.
* **Business Support+:** 24/7 engineer access for production workloads.
* **Enterprise Support:** Includes a designated **Technical Account Manager (TAM)**.
* **AWS Managed Services (AMS):** AWS engineers operate and maintain your cloud infrastructure.
* **Resources & Community:**
* **Support Center:** Hub for managing support cases and account help.
* **Documentation:** Official guides, tutorials, API references, and code samples.
* **Whitepapers:** Technical guidance documents published by AWS.
* **Blogs:** Announcements, insights, and technical walkthroughs.
* **re:Post:** Community-driven Q&A knowledge service for builders.
* **Knowledge Center:** Official FAQs addressing common technical issues.
* **Trust and Safety team:** Responsible for investigating and addressing reports of abuse involving AWS resources
* **AWS Partner Network (APN) & Partner Central:** Global partner community helping design/migrate workloads, managed via Partner Central.




<img width="826" height="460" alt="WhatsApp Image 2026-12-12 at 11 44 14 PM" src="https://github.com/user-attachments/assets/c64b31f6-c811-41dd-971d-1c3ef1cb5845" />
<img width="811" height="230" alt="WhatsApp Image 2026-12-12 at 10 13 54 PM" src="https://github.com/user-attachments/assets/73883a81-3508-437d-b9d1-e57cf108e8d2" />
<img width="826" height="184" alt="WhatsApp Image 2026-12-12 at 8 46 17 PM" src="https://github.com/user-attachments/assets/bf9dda99-883a-44f8-98e1-e00af31c4694" />
<img width="801" height="303" alt="WhatsApp Image 2026-12-12 at 7 46 43 PM" src="https://github.com/user-attachments/assets/99bdfbdc-c2e0-468c-87f3-4f0119db3246" />

