# 💻 Project Cloud Infrastructure & CI/CD Overview

This document details the architecture, deployment pipeline, and SSL configuration for the project's cloud infrastructure, which consists of a **React frontend** and a **Django backend**.

## 🚀 I. System Architecture

The project is deployed across two distinct environments: **Development (`dev`)** and **Production (`prod`)**.

* **Backend:** Hosted on **AWS Elastic Beanstalk (EB)** for managed application deployment.
* **Frontend:** Hosted on **AWS S3** for static content, served globally via **AWS CloudFront** for performance and HTTPS termination.
* **CI/CD:** Managed by **Travis CI** for automated build, test, and deployment.
* **Domain & SSL:** Custom domain management via **Namecheap** and SSL certificates provided by **AWS Certificate Manager (ACM)**.



---

## 🔒 II. Secure Communication (HTTPS) Setup

A key challenge was securing communication end-to-end, specifically ensuring the backend (hosted on EB) used HTTPS to satisfy the requirement from the frontend (hosted on CloudFront/Auth0 integration).

### A. SSL Certificate Provisioning (AWS Certificate Manager - ACM)

1.  **Domain Acquisition:** A custom domain (`collabdesk.me`) was acquired through a service like Namecheap.
2.  **Certificate Request:** A public certificate was requested from **AWS Certificate Manager (ACM)** for the root domain and necessary subdomains (e.g., `*.collabdesk.me`, `collabdesk.me`).
3.  **DNS Validation:** ACM requires domain ownership verification, typically through **CNAME DNS records**.
    * ACM provides a specific **CNAME host (Name)** and **Value** for each requested domain/subdomain.
    * These records must be added to the **Namecheap DNS management panel** (the domain registrar).
    * *Note:* Once these records are added, ACM automatically validates ownership, and the certificate status changes from `Pending Validation` to **`Issued`**.

### B. Backend HTTPS Configuration (Elastic Beanstalk)

The Issued ACM certificate was attached to the Elastic Beanstalk environment's **Load Balancer**.

* **Load Balancer Listener:** The Load Balancer's **HTTPS (port 443)** listener was configured to use the ACM certificate. This is where **SSL/TLS termination** occurs.
* **Security Groups (Crucial Detail):**
    * The Load Balancer's **Security Group** was configured to allow inbound traffic on **port 443 (HTTPS)**.
    * The EB instances' (servers hosting Django) **Security Group** was configured to allow inbound traffic *only* from the Load Balancer on **port 80 (HTTP)**. This is a secure best practice, as the Load Balancer handles the HTTPS termination and forwards the request over the secure internal network.

### C. Frontend HTTPS & Custom Domain (CloudFront)

The ACM certificate was also attached to the CloudFront distribution to serve the frontend over the custom domains (`dev.collabdesk.me` and `prod.collabdesk.me`).

1.  **CloudFront Custom SSL:** The `Alternate Domain Names (CNAMEs)` setting in CloudFront was configured with the desired custom domains.
2.  **Custom SSL Certificate:** The issued ACM certificate was selected for the distribution.
3.  **Namecheap DNS Records (Routing):** Appropriate **Alias/CNAME** records were created in Namecheap's DNS to point the custom frontend domains (`dev.collabdesk.me`, `prod.collabdesk.me`) to the respective CloudFront Distribution Domain Name.

### D. Unified API Connectivity

To ensure consistent connectivity, the API endpoint in the frontend code was configured using the custom backend domains (e.g., `api-dev.collabdesk.me`).

* **Namecheap DNS Records (Backend Routing):** CNAME records were set up in Namecheap to map the custom backend subdomains (e.g., `api-dev.collabdesk.me`, `api-prod.collabdesk.me`) to the respective Elastic Beanstalk environment URLs (e.g., `xyz-dev.elasticbeanstalk.com`).
* This approach makes the API URL in the frontend code **permanent and environment-agnostic**.

---

## ⚙️ III. Continuous Integration/Continuous Deployment (CI/CD) with Travis CI

Travis CI was used to automate the software delivery process, enforcing quality checks and automated deployment based on the branch.

| Stage | Trigger Branch | Environment | CI/CD Steps |
| :--- | :--- | :--- | :--- |
| **Development** | `develop` | `dev` | **Backend:** Build, Install requirements, Run checks/tests, **Deploy to Dev EB**. **Frontend:** Build, **Deploy to Dev S3**. |
| **Production** | `main` | `prod` | **Backend:** Build, Install requirements, Run checks/tests, **Deploy to Prod EB**. **Frontend:** Build, **Deploy to Prod S3**. |

### A. Backend Deployment Pipeline (Django on EB)

1.  **Build & Test:** Installation of dependencies and execution of tests and coverage checks.
2.  **Deployment:** Using the AWS Elastic Beanstalk deployment provider, the application source bundle is deployed to the correct environment based on the branch (e.g., `develop` deploys to the `dev` EB environment).

### B. Frontend Deployment Pipeline (React on S3/CloudFront)

1.  **Build:** Execution of `npm run build` to create the optimized, static production assets.
2.  **Deployment:** Using the AWS S3 deployment provider:
    * The built static files are uploaded and synced to the correct **S3 bucket**.
3.  **Cache Invalidation:** **A CloudFront cache invalidation request is triggered.** This step is essential to bypass the CloudFront cache and force edge locations to fetch the new content from S3 immediately.