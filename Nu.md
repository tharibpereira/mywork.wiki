<p align="center">
   <img width="15%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/Image_1.png>
</p>

# Leakage of AWS credentials
### Learn how to act if a security incident related to the leakage of AWS credentials is identified

This guide demonstrates how to contain or prevent an attack on our systems. For demonstration purposes, we’ll build the sequence of actions that has to be followed if an incident related to the leakage of AWS credentials happens. You can see the complete flow in our incident diagram.

## 1. Remove permissions
When the leakage of credentials is identified, the first action that must be taken is to remove all permissions from the affected users. 

**IAM permissions administrators**

Find the group of administrators that can help you during the removal of the permissions. Use the command `nu sec iam show group infosec-permissions-admin` to have the list of people with the ability to administer IAM permissions. Every person on this list is able to help you with the next steps. 

**Inline policies and user removal**

Contact one of the administrators from the list and ask him/her to follow the next steps executing the commands mentioned in each one.

1. Remove all inline policies from the affected IAM user: `nu iam disallow <user> Source`
2. Find all IAM groups for the affected user: `nu sec iam show <user>`
3. Remove the user from all groups: `nu sec iam remove <user> <groups>`

## 2. Communication

Every person affected must be aware of the incident. Find below the communication text to be sent to each group.

* Stakeholders

* Users: create a group with the affected people??????????? 

> Hi Luna! I hope you're having a great day,
> I'm reaching out about a possible security incident related to credentials identified by our Infosec team. Regarding this incident, we suspended your AWS permissions temporarily until we are 100% sure that every credential is safe.
> As we are still investigating the incident, we kindly ask you to keep it private until we have the all-clear from the Infosec team.
> Please let me know if you have any questions.
> Best wishes!


<p align="center">
   <img width="70%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/User_communication.PNG>
</p>

* Tech Manager/Eng Manager (via their Slack profile)

_There has been wrongful activity using this engineer's AWS account, please inform them that permissions associated with it have been temporarily blocked. Direct them to further understand the incident. Please advise them to keep the incident private until all-clear from Infosec"_

## 3. Generate new credentials
Generate a new keypair via AWS console
Send keypair to affected Nubanker via Slack direct message 
Along with the key pair,

https://github.com/nubank/nudev/blob/master/setupnu.sh or https://github.com/nubank/nu-setup
https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html

Hi Luna! I hope you're having a great day,
I'm reaching out about a possible security incident related to credentials identified by our Infosec team. Regarding this incident, we suspended your AWS permissions temporarily until we are 100% sure that every credential is safe.
As we are still investigating the incident, we kindly ask you to keep it private until we have the all-clear from the Infosec team.
Please let me know if you have any questions.
Best wishes!


<p align="left">
   <img width="70%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/User_communication.PNG>
</p>

* Tech Manager/Eng Manager (via their Slack profile)

_There has been wrongful activity using this engineer's AWS account, please inform them that permissions associated with it have been temporarily blocked. Direct them to further understand the incident. Please advise them to keep the incident private until all-clear from Infosec"_

## 3. Generate new credentials
Generate a new keypair via AWS console
Send keypair to affected Nubanker via Slack direct message 
Along with the key pair,

https://github.com/nubank/nudev/blob/master/setupnu.sh or https://github.com/nubank/nu-setup
https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html