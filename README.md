# AWS Elastic Beanstalk PaaS Stack

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

Cloud-native application deployment using AWS Elastic Beanstalk (PaaS) and a fully automated CI/CD pipeline via GitHub Actions.

## Project Objective

The goal was to migrate a legacy application to a **Platform-as-a-Service (PaaS)** model. This transition aimed to eliminate manual server administration, improve security, and ensure centralized observability and scalability.

### Case Study: Manual Administration vs. PaaS Automation

This project resolves specific operational bottlenecks found in the traditional server-based approach:

| Feature | Legacy Approach (The Problem) | Modern Approach (AWS PaaS) |
| :--- | :--- | :--- |
| **Deployment** | **Manual & Slow.** Required manual code pulls and build steps on servers. High risk of human error. | **Automated.** GitHub Actions builds and deploys artifacts automatically. Zero-touch delivery. |
| **Security** | **Weak.** Sensitive data hardcoded; required direct SSH access to production servers. | **Secure.** Credentials managed via GitHub Secrets. No SSH access required. |
| **Auto-Healing** | **None.** Application crashes required manual intervention to restart services. | **Native.** Beanstalk automatically detects and replaces unhealthy instances. |
| **Observability** | **Fragmented.** Logs stored locally on instances; no real-time metrics. | **Centralized.** Amazon CloudWatch aggregates logs and health metrics in one dashboard. |
| **Management** | **High Overhead.** Manual OS patching and environment configuration. | **Managed PaaS.** AWS handles platform updates, load balancing, and provisioning. |
| **Scalability** | **Static.** Fixed capacity regardless of traffic load. | **Dynamic.** Auto Scaling Groups adjust capacity based on demand. |

## Technology Stack

**Cloud Infrastructure (AWS):**
* **App Platform:** Elastic Beanstalk (Tomcat)
* **Load Balancer:** AWS Application Load Balancer (ALB)
* **Database:** Amazon RDS (MySQL)
* **Message Broker:** Amazon MQ (RabbitMQ)
* **Cache:** Amazon ElastiCache (Memcached)
* **Monitoring & Logs:** Amazon CloudWatch

**CI/CD & DevOps:**
* **Pipeline:** GitHub Actions
* **Artifact Storage:** Amazon S3
* **Build Tool:** Maven

### Configuration & Secrets

Sensitive configuration and credentials are strictly separated from the codebase. All critical data is encrypted and managed via GitHub Secrets, which are injected into the application environment during the deployment process.

**Required GitHub Secrets:**

* **AWS Permissions:**
    * `AWS_ACCESS_KEY_ID`
    * `AWS_SECRET_ACCESS_KEY`

* **Application Services:**
    * `DB_END`, `DB_USER`, `DB_PASS` (RDS Connection)
    * `MQ_URL`, `MQ_USER`, `MQ_PASS` (Amazon MQ Message Broker)
    * `MEM_HOST` (ElastiCache Endpoint)

## CI/CD Pipeline Workflow

The deployment process is fully automated and triggered by changes to the `main` branch:

1.  **Build & Test:** The workflow initializes an Ubuntu runner, sets up the JDK, and compiles the Java application using Maven to generate the build artifact (`.war`).
2.  **Artifact Upload:** The artifact is uploaded to a versioned **Amazon S3** bucket. A unique version label (based on Run ID) is generated to ensure traceability and rollback capabilities.
3.  **Deployment:** The pipeline triggers an AWS Elastic Beanstalk update. Beanstalk pulls the new artifact from S3 and performs a deployment to the running EC2 instances.
