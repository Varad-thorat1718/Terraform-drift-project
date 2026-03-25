# 🚀 Infrastructure Drift Detection using Terraform

## 📌 Project Overview

This project demonstrates how to detect and remediate infrastructure drift using Terraform and AWS.

Infrastructure was provisioned using Terraform, and manual changes were introduced via AWS Console to simulate drift. The drift was then detected and corrected to maintain consistency.

---

## 🎯 Objective

* Detect manual changes in AWS infrastructure
* Restore infrastructure to the desired Terraform state

---

## 🧰 Tools & Technologies

* Terraform
* AWS EC2
* AWS S3
* AWS Security Groups
* Amazon CloudWatch

---

## ⚙️ Steps Performed

### 1️⃣ Infrastructure Provisioning

* Created EC2 instance
* Created Security Group
* Created S3 bucket using Terraform

---

### 2️⃣ Drift Simulation

* Manually modified EC2 tag (MyServer → HackedServer)
* Modified Security Group rules

---

### 3️⃣ Drift Detection

* Used `terraform plan` to detect configuration changes

---

### 4️⃣ Remediation

* Used `terraform apply` to restore infrastructure
* All changes reverted to original state

---

### 5️⃣ Logging

* Configured CloudWatch for logging
* Set retention policy

---

## 📊 Outcome

* Successfully detected configuration drift
* Restored infrastructure to desired state
* Implemented logging for monitoring

---

## 💬 Key Learnings

* Infrastructure as Code (IaC)
* Terraform workflow (init, plan, apply)
* AWS resource management
* Drift detection and remediation

---

## 👨‍💻 Author

Varad Ankush Thorat

---

## ⭐ Conclusion

This project demonstrates a real-world DevOps use case where infrastructure consistency is maintained by detecting and fixing manual changes.
