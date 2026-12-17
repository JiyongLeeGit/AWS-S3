# AWS-S3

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
- Run this command: `aws configure --profile [your profile name]`
	- You will be prompted to provide 
