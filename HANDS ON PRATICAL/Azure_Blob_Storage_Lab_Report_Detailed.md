# Azure Blob Storage and Microsoft Entra ID (RBAC) Lab Report

------------------------------------------------------------------------

## 1. Lab Overview

This lab demonstrates:

-   Creation of an Azure Storage Account
-   Configuration of Azure Blob Storage
-   Uploading blobs to a container
-   Implementing Role-Based Access Control (RBAC)
-   Simulating true Reader-only access using Microsoft Entra ID
-   Validating access permissions

------------------------------------------------------------------------

## 2. Resource Group Creation

A new Resource Group was created to logically organize all lab
resources.

**Resource Group Name:** RG-Azure-Storage-Lab\
**Region:** Central India

------------------------------------------------------------------------

## 3. Storage Account Creation

A General Purpose v2 Storage Account was created with the following
configuration:

-   Performance: Standard
-   Redundancy: Locally Redundant Storage (LRS)
-   Account Kind: StorageV2 (General Purpose v2)
-   Secure transfer required: Enabled

### Screenshot -- Create Storage Account (Basics Tab)

![Create Storage Account](screenshots/create-storage-account.png)

------------------------------------------------------------------------

## 4. Storage Account Overview

After deployment, the Storage Account was successfully provisioned.

Key Properties: - Location: Central India - Replication: LRS - Default
Access Tier: Hot - Secure transfer: Enabled

### Screenshot -- Storage Account Overview

![Storage Account Overview](screenshots/storage-account-overview.png)

------------------------------------------------------------------------

## 5. Blob Container Creation

A Blob container named:

**lab-container**

was created inside the storage account.

### Screenshot -- Blob Container

![Blob Container](screenshots/blob-container.png)

------------------------------------------------------------------------

## 6. Blob Upload

A sample file was uploaded successfully to test functionality.

Blob Details: - Name: unnamed.jpg - Blob Type: Block Blob - Access Tier:
Hot

### Screenshot -- Successful Upload

![Blob Upload Success](screenshots/blob-upload-success.png)

------------------------------------------------------------------------

## 7. Microsoft Entra ID User Creation

A new test user was created to simulate restricted access.

**User Name:** storage-reader-test\
**User Type:** Member

### Screenshot -- Entra User Overview

![Entra User](screenshots/entra-user.png)

------------------------------------------------------------------------

## 8. Role Assignment (RBAC Configuration)

The following role was assigned:

Role: Reader\
Scope: This Storage Account

This ensures read-only access without write permissions.

### Screenshot -- Role Assignment

![Role Assignment](screenshots/role-assignment.png)

------------------------------------------------------------------------

## 9. Access Validation (Reader-Only Simulation)

The test user logged in using Microsoft Entra ID.

Expected Behavior: - User can view blobs - User cannot upload new
blobs - User receives authorization error when attempting write
operations

### Screenshot -- Failed Upload (Authorization Error)

![Authorization Failure](screenshots/authorization-error.png)

This confirms correct RBAC implementation.

------------------------------------------------------------------------

## 10. Effective Access Verification

Using Access Control (IAM) → Check Access:

Verified that: - Owner role is assigned at Subscription level (admin
user) - Reader role is assigned to storage-reader-test at resource level

### Screenshot -- IAM Role Assignments

![IAM Roles](screenshots/iam-roles.png)

------------------------------------------------------------------------

## 11. Security Best Practices Implemented

-   Secure transfer required (HTTPS only)
-   Least privilege principle applied
-   Separate test user for RBAC validation
-   No anonymous blob access enabled

------------------------------------------------------------------------

## 12. Conclusion

This lab successfully demonstrated:

-   Azure Blob Storage configuration
-   Microsoft Entra ID user management
-   Role-Based Access Control (RBAC)
-   Practical validation of Reader-only permissions

The test confirms that: RBAC policies are correctly enforced and write
operations are blocked for users with Reader role.

------------------------------------------------------------------------

## End of Report
