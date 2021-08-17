<p align="center">
   <img width="15%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/Image_1.png>
</p>

# Leakage of AWS credentials
Learn how to make sure an attack on the website or app is not happening.

This guide demonstrates how to contain or prevent an attack on our systems. For demonstration purposes, we’ll build the sequence of actions that has to be followed if an incident related to the leakage of AWS credentials happens. You can see the complete flow in our sequence diagram.

**Prerequisites**

* 
* 
* 
* 

## 1. Remove all permissions from the affected AWS user.
When the leakage of credentials is identified, the first action that must be taken is to remove all permissions from the affected users. The steps below will show you how to remove these permissions without revoking the credentials. 

### Step 1.1: IAM permissions responsible
Use the command `nu sec iam show group infosec-permissions-admin` to have the list of people with the ability to administer IAM permissions. 

### Step 1.2: Remove inline policies
Ask this person to execute the command `nu iam disallow <user> Source` to remove all inline policies from the affected IAM user. 

### Step 1.3: Find all IAM groups
With all inline policies removed ask the administrator to execute first the command `nu sec iam show <user>` to find all IAM groups for the affected user and then `nu sec iam remove <user> <groups>` to remove the user from all groups.

## 2. Inform the stakeholders affected
Let all stakeholders affected know about the removal of their credentials.

## 3. Send Slack message to the affected user
Use Slack to inform every user affected. 

_Your AWS permissions have been temporarily suspended pending an investigation into a possible compromise. If you have questions about this, please get in touch with. Please keep the incident private until all-clear from Infosec._

## 4. Send Slack message to Tech Manager/Eng Manager's person via their Slack profile

_There has been wrongful activity using this engineer's AWS account, please inform them that permissions associated with it have been temporarily blocked. Direct them to further understand the incident. Please advise them to keep the incident private until all-clear from Infosec"_

## 5. Revoke the affected AWS credentials:

## 6. Find a person with the ability to administer IAM permissions:

`nu sec iam show group infosec-permissions-admin`

## 7. Ask them to disable/delete the affected credentials using the AWS console

## 8. Generate new credentials

## 9. Generate a new keypair via AWS console

## 10.Send keypair to affected Nubanker via Slack direct message 

## 11. Along with the key pair,

https://github.com/nubank/nudev/blob/master/setupnu.sh or https://github.com/nubank/nu-setup
https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html