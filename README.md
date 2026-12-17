# AWS-S3 (Windows)

## Step 1. Install official AWS CLI v2 MSI
- Open your PowerShell
- Download installation AWS wizard (copy and paste the following command in your PowerShell): 
`Invoke-WebRequest -Uri "https://awscli.amazonaws.com/AWSCLIV2.msi" -OutFile "$env:TEMP\AWSCLIV2.msi"`
- Execute the installation wizard (copy and paste the following command in your PowerShell):
`msiexec.exe /i "$env:TEMP\AWSCLIV2.msi"`
- Follow the instruction in the installation wizard
	- In Custom Setup, you will see two options 1) AWS Command Line Interface V2 will be installed on local hard drive [default] and 2) Entire feature will be installed on local hard drive. I just left it to default.
	- You will also need to use Privilege Elevation Tool - Selft Service to generate username and passward to start the installation
	
- Close the PowerShell and reopen it
- Run aws --version to verify
	- you would see "aws-cli/2.44.2 Python/3.14.10 Windows/11 exe/AMD64"
	
## Step 2. Save your access key & secret key
- Run this command on your PowerShell: `aws configure --profile landslide`
- You will be prompted to provide
	- AWS Access Key ID: see Matt's email
	- AWS Secret Access Key: see Matt's email
 	- Default region name: us-east-1
 	- Default region name: json
 	- Configure AWS skills and the AWS MCP server for your AI coding agent(s)? n

## Step 3. Set your S3 endpoint
- Run this command on your PowerShell: `aws configure set endpoint_url https://vast01-ornl-or.vast01.ornl.gov --profile landslide`
- Run this command on your PowerShell: `aws configure set s3.addressing_style path --profile landslide`

## Step 4. Test the connection
- Run this command on your PowerShell: `aws s3 ls s3://landslideldrd --profile landslide --no-verify-ssl`
