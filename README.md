# Secure-Cloud-Hosting-AWS
An enterprise-grade, highly available, and secure static web application architecture deployed natively on Amazon Web Services (AWS). This project shifts the focus away from traditional backend code management and entirely onto cloud infrastructure security, perimeter defense, and least-privilege data isolation.


# 🏗️ Architectural Topology

<img width="1408" height="768" alt="architecture working" src="https://github.com/user-attachments/assets/93eb8227-f4d9-4f61-99ae-247c6f6a0f68" />



## 🚀 Executive Summary & Core Intentions

When deploying public-facing web assets, directly exposing storage layers to the public internet presents significant security vulnerabilities. This project establishes an **Edge-First Defense Strategy** by locking down core assets in an isolated environment and routing all inbound traffic through an encrypted, firewalled content delivery pipeline.

All cloud resources were built and provisioned using a dedicated **IAM Administrator User Role**, enforcing strict segregation of duties and keeping the AWS Root Account entirely isolated from daily operations.

---

## 🛠️ The Tech Stack (Deep Dive)

### 📦 Storage & Core Layer: Amazon S3
*   **Data Isolation:** Built a centralized object storage bucket with the **Block All Public Access** policy strictly enabled.
*   **Modern Access Controls:** Outdated Object Access Lists (ACLs) were explicitly disabled, turning over all access governance to modern IAM bucket policies.
*   **Cost Control Optimization:** Bucket versioning was left deactivated to prevent unnecessary redundant file tracking and eliminate hidden storage cost compounding.

### ⚡ Global Delivery Layer: Amazon CloudFront
*   **Edge Caching:** Implemented a global Content Delivery Network (CDN) to serve content from AWS Edge Locations, massively dropping latency for end users.
*   **Origin Access Control (OAC):** Configured CloudFront with native OAC. This serves as a cryptographic handshake that allows the S3 bucket to recognize and trust *only* CloudFront. Any external request attempting to reach the S3 bucket URL directly is rejected with a `403 Access Denied` response.
*   **Routing Integrity:** Configured the `Default Root Object` pattern to serve the core `index.html` file seamlessly at the primary endpoint.

### 🧱 Perimeter Security Layer: AWS WAF (Web Application Firewall)
*   **Global Threat Intelligence:** Deployed a Web Access Control List (Web ACL) mapped globally to the CloudFront distribution layer.
*   **Automated Mitigation:** Integrated the **Amazon IP Reputation List** rule group. This managed firewall layer continuously inspects incoming packets at the edge and automatically drops traffic stemming from known malicious actors, bad bots, or scanners before they ever interact with the infrastructure.

---

## 🔐 Key Security Governance Demonstrated

### 1. The Principle of Least Privilege
The private S3 bucket policy operates under a strict "deny-by-default" security posture. Access is granted explicitly via a scoped JSON policy block that only permits the specific CloudFront distribution ARN to execute `s3:GetObject` actions. 

### 2. Defense in Depth
By layering AWS WAF over Amazon CloudFront, the environment mitigates Layer 7 (Application Layer) exploits at the cloud boundary, protecting the infrastructure from targeted resource exhaustion attacks.

---

## 📈 Professional Takeaways & Cloud Competency

By successfully implementing this architecture, I have mastered the foundational core skills expected of an Associate Cloud Engineer:
1.  **Identity Governance:** Differentiating and safely managing root operations vs. scoped IAM administrative workflows.
2.  **Infrastructure Hardening:** Restricting public exposure of storage boundaries while ensuring authorized system delivery lines remain operational.
3.  **Edge Defense Strategy:** Implementing and configuring edge routing rules and firewall filters to counter basic automated internet vectors.

---
*Built entirely by a Cloud Engineering Practitioner focused on Security and Architecture.*
