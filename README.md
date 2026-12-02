# EXPERIMENT 4: ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE

## Objective
To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and risk level.

---

## 1. Software / Cloud Services Required
* AWS Account
* Microsoft Azure Account
* Web Browser
* Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
| :--- | :--- |
| AWS | Amazon S3 |
| Microsoft Azure | Azure Blob Storage |

---

## PART A — AWS S3 STORAGE ASSESSMENT

### Step 1: Login to AWS
1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.


### Step 2: Select the S3 Bucket
1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record:
   * Bucket name
   * AWS Region
   * Number/type of objects

**Screenshot: S3 bucket overview.**

<img width="1808" height="857" alt="image" src="https://github.com/user-attachments/assets/9c8975d2-9a51-4f59-a335-ddcf1af9551f" />


### Step 3: Check Block Public Access
1. Open the S3 bucket.
2. Select **Permissions**.
3. Locate **Block public access (bucket settings)**.
4. Check **Block all public access**.

**Record:**
* **ON** → Secure configuration
* **OFF** → Potential public-access risk

**Screenshot: Block Public Access settings.**


<img width="1802" height="862" alt="image" src="https://github.com/user-attachments/assets/3d80774b-c263-4384-b2e3-5055380c0421" />

### Step 4: Check Bucket Versioning
1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:** Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot: Bucket Versioning.**

<img width="1791" height="857" alt="image" src="https://github.com/user-attachments/assets/885b1a97-1036-4c67-9de2-552682e32535" />

### Step 5: Check Default Encryption
1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

**Possible configurations include:**
* SSE-S3
* SSE-KMS
* DSSE-KMS

**Security purpose:** Encryption protects stored data from unauthorized disclosure.

**Screenshot: Default Encryption.**

<img width="1800" height="863" alt="image" src="https://github.com/user-attachments/assets/18ca59fa-3442-4571-a62d-c27799f3bc67" />



### Step 6: Check Bucket Policy
1. Select **Permissions**.
2. Locate **Bucket policy**.
3. Check whether a bucket policy exists.

**Record:**
* Policy exists
* No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot: Bucket Policy section.**

<img width="1802" height="867" alt="image" src="https://github.com/user-attachments/assets/a37fe19e-d1a7-4776-afe9-a4624adde967" />

### Step 7: Check Object Ownership and ACL
1. In **Permissions**, locate **Object Ownership**.
2. Record the current configuration.

**A common secure configuration is:** `Bucket owner enforced`

This means:
* ACLs are disabled.
* Objects are owned by the bucket owner.
* Access is controlled using policies.

**Screenshot: Object Ownership.**
<img width="1792" height="852" alt="image" src="https://github.com/user-attachments/assets/2c10df46-9f08-4bb7-bb2a-211a66759545" />



### Step 8: Check Server Access Logging
1. Go to **Properties**.
2. Locate **Server access logging**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:** Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot: Server Access Logging.**

<img width="1811" height="858" alt="image" src="https://github.com/user-attachments/assets/15899112-fd98-4c71-86b4-17b8b72b61ab" />



---

## PART B — SCREENSHOTS TO SUBMIT

### AWS S3
Students should capture:

**1. S3 Bucket overview**


<img width="1808" height="857" alt="image" src="https://github.com/user-attachments/assets/9c8975d2-9a51-4f59-a335-ddcf1af9551f" />



**2. Block Public Access**
<img width="1802" height="862" alt="image" src="https://github.com/user-attachments/assets/3d80774b-c263-4384-b2e3-5055380c0421" />




**3. Bucket Versioning**

<img width="1791" height="857" alt="image" src="https://github.com/user-attachments/assets/885b1a97-1036-4c67-9de2-552682e32535" />



**4. Default Encryption**
<img width="1800" height="863" alt="image" src="https://github.com/user-attachments/assets/18ca59fa-3442-4571-a62d-c27799f3bc67" />




**5. Bucket Policy**
<img width="1802" height="867" alt="image" src="https://github.com/user-attachments/assets/a37fe19e-d1a7-4776-afe9-a4624adde967" />



**6. Object Ownership / ACL**
<img width="1792" height="852" alt="image" src="https://github.com/user-attachments/assets/64dab2ac-7304-4aee-8005-3b47d5e1aaf8" />




**7. Server Access Logging**

<img width="1811" height="858" alt="image" src="https://github.com/user-attachments/assets/15899112-fd98-4c71-86b4-17b8b72b61ab" />


---

## RESULT
The storage assets in AWS S3 and Microsoft Azure Blob Storage were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.
