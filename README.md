# Cloud-Storage-creation-S3-and-Launching-an-EC2-Instance-in-AWS
Ex.2 Cloud storage creation (S3) and launching an (Ec2) instance in AWS
Aim:
To create a Simple Storage Service (S3) in AWS and to launch an EC2 instance in AWS. 
Procedure
a)	Steps to Create a first S3 Bucket:
Step 1: Sign in to the AWS Management Console
Go to https://console.aws.amazon.com/s3.
Step 2: Open the S3 Service
In the console, type S3 in the search bar and select S3 to open the service dashboard.
Step 3: Create Bucket
Click the Create bucket button.
Step 4: Configure Bucket Settings
•	Bucket name: Choose a globally unique name.
•	AWS Region: Select the region where you want to store your data.
Step 5: Object Ownership
Choose between:
	ACLs disabled (recommended) – Bucket owner has full control.
	ACLs enabled – Control access via access control lists.
Step 6: Block Public Access Settings
By default, all public access is blocked. Leave it as-is unless you need public access.
Step 7: Bucket Versioning (optional)
Choose whether to enable versioning for objects in the bucket.
Step 8: Encryption (optional)
Select encryption options (SSE-S3, SSE-KMS, or none).
Step 9: Advanced Settings (optional)
Add tags, configure logging, etc.
Step 10: Create the Bucket
Click Create bucket at the bottom of the page.
b)	i. Steps to launch an EC2 Instance
1.	Go to the EC2 Dashboard in AWS Console.
2.	Click on “Launch Instance”.
3.	Choose an Amazon Machine Image (AMI) (e.g., Amazon Linux).
4.	Select an instance type (e.g., t2.micro for Free Tier).

5.	Create or choose a key pair for SSH access.
6.	Configure network settings (use default VPC/subnet).
7.	Configure storage (default root volume is fine).
8.	Review the settings and click “Launch Instance”.
9.	Wait for the instance to enter the running state.

c)	Step 3: Connect to Your Instance
•	Linux: Use SSH command with your .pem key.
•	Windows: Use RDP with decrypted admin password.

d)	Steps to Clean Up (Terminate the Instance)
1.	Go to EC2 Instances.
2.	Select your instance → Instance State → Terminate.


Snap Shots:
 
<img width="1852" height="1033" alt="Screenshot 2026-12-01 081839" src="https://github.com/user-attachments/assets/e1c5b32a-ef1b-4c0c-a981-aa18840fcfc4" />

<img width="1865" height="1042" alt="Screenshot 2026-12-01 082245" src="https://github.com/user-attachments/assets/485f1223-a1b0-46c3-ae97-9e6b1204a295" />

<img width="1910" height="1026" alt="Screenshot 2026-12-01 082918" src="https://github.com/user-attachments/assets/1814bac7-d97f-4fcf-b4e7-09bdb6af8e15" />

<img width="1861" height="1047" alt="Screenshot 2026-12-01 083424" src="https://github.com/user-attachments/assets/095c0cb7-71c3-496c-946f-dd3a61f8518f" />

<img width="1863" height="1037" alt="Screenshot 2026-12-01 084125" src="https://github.com/user-attachments/assets/81a287f3-b43a-4dee-969e-3ba547530039" />

<img width="1862" height="1037" alt="Screenshot 2026-12-01 084151" src="https://github.com/user-attachments/assets/e571cc1e-9376-4f34-a2f7-f1d077e72b77" />

Result:
Thus, a Simple Storage Service (S3) and EC2 (Elastic Compute Cloud) - instance has been successfully created and launched in AWS
