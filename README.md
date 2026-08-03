# Lab 1: Cloud Account Security, Identity & Access Management

## Course Information

| Item           | Details                                                      |
| -------------- | ------------------------------------------------------------ |
| **Course**     | IKB42603 Cloud Computing Security Essentials                 |
| **Lab**        | Lab 1 – Cloud Account Security, Identity & Access Management |
| **Name**       | SYAZREEN BALQIS BINTI ALAN SHAHRIN                           |
| **Student ID** | 52215124322                                                  |
| **Date**       | 3 August 2026                                                |

---

# Objective

The objective of Lab 1 is to understand and implement cloud identity and access management principles using LocalStack and Kubernetes. The lab demonstrates how cloud identities, permissions, groups, policies, and role-based access control (RBAC) are used to enforce the principle of least privilege. It also provides practical experience in creating IAM users, managing access keys, assigning permissions through groups, and verifying authorization using Kubernetes RBAC.

---

# Learning Outcomes

After completing this lab, the following learning outcomes were achieved:

* Understand the purpose of cloud identities and Identity & Access Management (IAM).
* Apply the principle of least privilege using IAM users, groups, and policies.
* Create administrative and read-only IAM users.
* Configure and manage access keys securely.
* Understand credential hygiene and key rotation.
* Create Kubernetes namespaces, roles, and role bindings.
* Verify authorization using Kubernetes RBAC.
* Differentiate between authentication and authorization in cloud environments.

---

# Environment Summary

| Component               | Status     | Evidence                            |
| ----------------------- | ---------- | ----------------------------------- |
| LocalStack IAM          | Running    | EVIDENCE/01-sts-identity.jpeg        |
| IAM Admin Group         | Configured | EVIDENCE/02-admin-group.jpeg         |
| Read-Only Analyst User  | Configured | EVIDENCE/03-analyst-policy.jpeg      |
| Access Key              | Created    | EVIDENCE/04-access-key.jpeg          |
| Access Key Rotation     | Completed  | EVIDENCE/05-access-key-inactive.jpeg |
| Kubernetes Namespaces   | Created    | EVIDENCE/06-namespaces.jpeg          |
| RBAC RoleBinding        | Configured | EVIDENCE/07-rolebinding.jpeg         |
| RBAC Authorization Test | Successful | EVIDENCE/08-rbac-test.jpeg           |
| RBAC Verification YAML  | Verified   | EVIDENCE/09-rolebinding-yaml.jpeg    |

---

# Task 1 – Map the Cloud Identity Landscape

Cloud Identity and Access Management (IAM) controls who can access cloud resources and what actions they are permitted to perform.

## Identity Concepts

| Concept    | Purpose                                                                               |
| ---------- | ------------------------------------------------------------------------------------- |
| Root User  | The account owner with unrestricted access to all cloud resources.                    |
| IAM User   | A permanent identity representing an individual user or application.                  |
| IAM Policy | A document that defines permissions by specifying allowed or denied actions.          |
| IAM Group  | A collection of IAM users that share the same permissions.                            |
| IAM Role   | A temporary identity that grants permissions without requiring permanent credentials. |

---

# Task 2 – Create a Least-Privilege Administrator

A dedicated administrator account was created instead of using the root account. An **Admins** group was created and the **AdministratorAccess** policy was attached to the group. The CloudAdmin user was then added to the group so that permissions were inherited through group membership.

## Commands Used

```bash
aws $EP iam create-group --group-name Admins

aws $EP iam attach-group-policy --group-name Admins --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

aws $EP iam create-user --user-name CloudAdmin_Syazreen

aws $EP iam add-user-to-group --group-name Admins --user-name CloudAdmin_Syazreen

aws $EP iam get-group --group-name Admins
```

### Explanation

Using groups instead of assigning permissions directly to users simplifies administration and follows security best practices. Future permission changes only need to be applied once to the group rather than individually to each user.

### Evidence

**Figure 1.** Operating identity verification.

<img width="574" height="136" alt="01-sts-identity" src="https://github.com/user-attachments/assets/3c2cc5d5-b6e3-4a63-8553-54a7a0068fdb" />


**Figure 2.** CloudAdmin user successfully added to the Admins group.

<img width="605" height="343" alt="02-admin-group" src="https://github.com/user-attachments/assets/a0c219e8-b26b-477f-9511-777ee91cb677" /> 

---

# Task 3 – Create a Least-Privilege Analyst User

A second IAM user named **Analyst** was created with only the **AmazonS3ReadOnlyAccess** policy attached. Unlike the administrator account, this user cannot modify cloud resources.

## Commands Used

```bash
aws $EP iam create-user --user-name Analyst_Syazreen

aws $EP iam attach-user-policy --user-name Analyst_Syazreen --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

aws $EP iam list-attached-user-policies --user-name Analyst_Syazreen
```

### Explanation

The Analyst account demonstrates the principle of least privilege by granting only the permissions required to perform read-only tasks. Restricting permissions minimizes potential damage if the account is compromised.

### Evidence

**Figure 3.** Analyst user attached only to the AmazonS3ReadOnlyAccess policy.

<img width="647" height="173" alt="03-analyst-policy" src="https://github.com/user-attachments/assets/b844522c-efb9-4099-99cc-cae66b0280df" />

---

# Task 4 – Credential Hygiene and Access Keys

Programmatic access was configured by creating an access key for the Analyst user. The access key was later deactivated to demonstrate key rotation and credential management.

## Commands Used

```bash
aws $EP iam create-access-key --user-name Analyst_Syazreen

aws $EP iam list-access-keys --user-name Analyst_Syazreen

aws $EP iam update-access-key --user-name Analyst_Syazreen --access-key-id <AccessKeyId> --status Inactive
```

### Explanation

Long-lived credentials increase security risks. Deactivating unused access keys demonstrates good credential hygiene and reduces the possibility of unauthorized access.

### Evidence

**Figure 4.** Analyst access key created successfully.

<img width="533" height="211" alt="04-access-key" src="https://github.com/user-attachments/assets/9f49f03e-d58b-4a63-9b98-e3af1e3d5daf" />

**Figure 5.** Access key deactivated after rotation.

<img width="531" height="214" alt="05-access-key-inactive" src="https://github.com/user-attachments/assets/d68f945b-dc46-44d5-a97b-6110694ee0ae" />

---

# Task 5 – Create Kubernetes Namespaces

Two namespaces, **dev** and **prod**, were created to separate development and production resources within the Kubernetes cluster.

## Commands Used

```bash
kubectl create namespace dev

kubectl create namespace prod

kubectl get namespaces
```

### Explanation

Namespaces isolate workloads and resources, improving organization and enhancing security by separating different environments.

### Evidence

**Figure 6.** Kubernetes namespaces successfully created.

<img width="320" height="165" alt="06-namespaces" src="https://github.com/user-attachments/assets/de474bfc-e980-4dbc-9272-9fd91dd2cdec" />

---

# Task 6 – Configure Kubernetes RBAC

A service account, role, and role binding were created within the **dev** namespace to implement least-privilege access control.

## Commands Used

```bash
kubectl create serviceaccount dev-user -n dev

kubectl create role pod-reader -n dev --verb=get,list,watch --resource=pods

kubectl create rolebinding dev-user-binding -n dev --role=pod-reader --serviceaccount=dev:dev-user
```

### Explanation

The role grants permission only to view pods. The RoleBinding assigns this role to the service account, ensuring the user receives only the intended permissions.

### Evidence

**Figure 7.** RoleBinding successfully created.

<img width="401" height="86" alt="07-rolebinding" src="https://github.com/user-attachments/assets/329544bf-08b4-4df6-b345-267cf32e040c" />

---

# Task 7 – Verify RBAC Authorization

Authorization was verified using the `kubectl auth can-i` command.

## Commands Used

```bash
kubectl auth can-i list pods -n dev --as=$SA

kubectl auth can-i delete pods -n dev --as=$SA

kubectl auth can-i list pods -n prod --as=$SA
```

### Explanation

The service account was authorized to list pods in the **dev** namespace but denied permission to delete pods or access resources in the **prod** namespace. This confirms that RBAC correctly enforces the principle of least privilege.

### Evidence

**Figure 8.** RBAC authorization results (YES / NO / NO).

<img width="466" height="162" alt="08-rbac-test" src="https://github.com/user-attachments/assets/a1bd96c4-ebdb-434a-99a6-f988b6f7fc62" />

**Figure 9.** RoleBinding YAML verification.

<img width="587" height="304" alt="09-rolebinding-yaml" src="https://github.com/user-attachments/assets/11a5842c-e099-491b-a8fb-9cec7b3cd612" />

---

# Short Answer Questions

## Q1. Why is attaching policies to groups better than attaching them directly to users?

Attaching policies to groups simplifies permission management because multiple users can inherit the same permissions from a single group. Any future changes only need to be applied to the group, improving consistency and reducing administrative effort.

---

## Q2. What is the difference between an IAM User and an IAM Role?

An IAM User is a permanent identity with long-term credentials, while an IAM Role is a temporary identity that provides short-term permissions without permanent credentials.

---

## Q3. Explain least privilege using the Analyst account.

The Analyst account was granted only read-only access to Amazon S3. If the account were compromised, an attacker would be unable to modify or delete resources, reducing the overall security impact and limiting the blast radius.

---

## Q4. What is the difference between a Role and a RoleBinding in Kubernetes?

A Role defines the permissions that are allowed within a namespace. A RoleBinding assigns those permissions to a specific user, group, or service account.

---

## Q5. Why did the developer service account fail to access the production namespace?

The service account was bound only to a role within the development namespace. Since no permissions were granted in the production namespace, Kubernetes denied access. This demonstrates the principle of least privilege.

---

# Challenges Encountered

One challenge encountered during this lab was ensuring that LocalStack and the Kubernetes cluster were running correctly before executing IAM and RBAC commands. Additionally, care was required when copying access key IDs during key rotation to avoid command errors. After verifying each command step-by-step, all tasks were completed successfully.

---

# Lessons Learned

This lab provided practical experience in implementing cloud identity management and access control. It demonstrated how IAM users, groups, and policies are used to manage permissions securely while following the principle of least privilege. The lab also showed how Kubernetes RBAC enforces authorization by allowing only explicitly granted actions. Overall, the exercises reinforced the importance of minimizing permissions, protecting credentials, and applying secure access control mechanisms in cloud environments.

---

# References

* IKB42603 Cloud Computing Security Essentials – Lab 1 Manual.
* Docker Documentation.
* AWS IAM Documentation.
* AWS CLI Documentation.
* Kubernetes Documentation.
* Kubernetes RBAC Documentation.
* LocalStack Documentation.

---

# Conclusion

Lab 1 was completed successfully. Cloud identities were created and managed using LocalStack IAM, demonstrating the use of users, groups, policies, and access keys while applying the principle of least privilege. Kubernetes RBAC was configured using namespaces, roles, and role bindings, and authorization tests confirmed that permissions were enforced correctly. The lab strengthened practical knowledge of cloud identity management and secure access control, providing a solid foundation for future cloud security exercises.
