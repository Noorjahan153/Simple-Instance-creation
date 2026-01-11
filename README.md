🚀 How to Launch a Simple EC2 Instance on AWS

Step 1: Open AWS Console
- Log in to your AWS Management Console.
- In the search bar, type EC2 and select it.
- EC2 (Elastic Compute Cloud) provides virtual servers in the cloud.

Step 2: Go to Instances
- In the EC2 dashboard, click on Instances from the left-hand menu.
- Click on Launch instance (top-right corner).

Step 3: Configure the EC2 Instance
1  Name the Instance
- Enter a name for your EC2 instance (e.g., My-First-EC2).
  
2️ Choose an Amazon Machine Image (AMI)
- Select Amazon Linux 2 or Amazon Linux 2023 (Free Tier eligible).
  
3️ Choose Instance Type
- Select t2.micro (1 GB memory – Free Tier eligible).
  
4️ Create or Select a Key Pair
- Choose an existing key pair or create a new one.
- Download and save the .pem file securely (required for SSH access).
  
5️ Configure Network Settings (Security Group)
- Allow required traffic:
- SSH (Port 22) – for Linux login
- HTTP (Port 80) – optional (for web server)
- Set source as My IP or Anywhere (based on use case).
  
6️ Configure Storage
- Default storage (8 GB gp3) is sufficient for basic usage.

Step 4: Launch the Instance
- Review all configurations.
- Click Launch instance.

Step 5: Instance States Explained
- Pending → Instance is initializing.
- Running → Instance is ready to use.
- Stopped → Instance is shut down.
- Terminated → Instance is permanently deleted.

Step 6: Status Checks
- Navigate to the Status Checks tab.
- Ensure 2/2 checks passed:
- System Status Check
- Instance Status Check
✅ This indicates the instance is healthy.

✅ Conclusion
- You have successfully launched a simple EC2 instance and it is ready for use.
