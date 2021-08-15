<p align="center">
   <img width="15%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/Image_1.png>
</p>

# Leakage of AWS credentials
Learn to make sure an attack on the website or app is not happening.

This guide demonstrates how to... For demonstration purposes, we’ll build ... to people looking for a place to rent. You can use the concepts covered in this guide in other applications as well. You can see a complete onboarding flow in action in our sample end-to-end Express integration.

Prerequisites
.
.
.


***

### 1. Remove all permissions from the affected AWS user.
**Step 1.1.** Find a person with the ability to administer IAM permissions. To do so, on the command line, type the following:

`nu sec iam show group infosec-permissions-admin`

**Step 1.2.** Ask them to remove all inline policies from the affected IAM user

`nu iam disallow <user> Source`

**Step 1.3.** Ask then to find all IAM groups for the affected user, and remove the user from all
groups

`nu sec iam show <user>`


`nu sec iam remove <user> <groups>`

### 2. Communicate to relevant stakeholders

### 3. Send Slack message to affected user

> Your AWS permissions have been temporarily suspended pending an investigation into a possible compromise. If you have questions about this, please get in touch with. Please keep the incident private until all-clear from Infosec.

### 4. Send Slack message to Tech Manager/Eng Manager's person via their Slack profile

> There have been wrongful activity using this engineer's AWS account, please inform them that permissions associated with it have been temporarily blocked. Direct them to further understand the incident. Please advise them to keep the incident private until all-clear from Infosec"

### 5. Revoke the affected AWS credentials:

### 6. Find a person with the ability to administer IAM permissions:

`nu sec iam show group infosec-permissions-admin`

### 7. Ask them to disable/delete the affected credentials using the AWS console


### 8. Generate new credentials

### 9. Generate a new keypair via AWS console

### 10.Send keypair to affected Nubanker via Slack direct message 

### 11. Along with the key pair,

https://github.com/nubank/nudev/blob/master/setupnu.sh or https://github.com/nubank/nu-setup
https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html