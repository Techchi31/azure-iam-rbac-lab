# Azure Identity & Access Management (IAM) & Role-Based Access Control (RBAC) Lab

## 📌 Project Overview
This project demonstrates how to securely manage cloud identities and access control in Microsoft Azure using **Microsoft Entra ID** and **Role-Based Access Control (RBAC)**. 

By avoiding individual user permission assignments and leveraging group-based roles, this setup aligns with cloud security best practices and the **Principle of Least Privilege (PoLP)**.

---

## ⚙️ What Was Built
1. **Microsoft Entra ID Configuration:**
   * Created a custom Cloud Security Group named `Developer-Group`.
   * Configured the membership type as **Assigned** to manually manage developer access.
   * Added designated user identities to the group.

2. **Role-Based Access Control (RBAC) Implementation:**
   * Targeted a specific custom resource group (`rg-web-demo`).
   * Assigned the built-in **Reader** role to `Developer-Group`.
   * Verified that all group members inherited read-only access to the resource group without administrative or write privileges.

---

## 📸 Proof of Work

### Step 1: Group Creation in Entra ID
Our newly deployed Cloud Security Group with active membership.

![Groups Overview](https://github.com/Techchi31/azure-iam-rbac-lab/blob/main/WhatsApp%20Image%202026-07-16%20at%2017.05.24.jpeg) 


### Step 2: RBAC Assignment
The final role assignment showing `Developer-Group` successfully assigned the Reader role at the Resource Group scope.

![RBAC Assignment](https://github.com/Techchi31/azure-iam-rbac-lab/blob/main/WhatsApp%20Image%202026-07-16%20at%2017.06.39.jpeg) 


---

## 💡 Key Takeaways
* **Scalability:** Managing access via groups instead of individual users dramatically reduces administrative overhead and onboarding/offboarding complexity.
* **Security & Least Privilege:** Assigning a scoped `Reader` role ensures that developers can monitor and view resources without the risk of accidental modification or deletion.
