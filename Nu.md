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

## 2. Stakeholders Communication

Every person affected must be aware of the incident. Use [Slack](https://slack.com) to get in touch with each group of people and find the communication pattern below.

**Users**

```
Hi ***! I hope you're having a great day,

I'm reaching out about a possible security incident related to credentials identified by our Infosec team. Regarding this incident, we suspended your AWS permissions temporarily until we are 100% sure that every credential is safe.

As we are still investigating the incident, we kindly ask you to keep it private until we have the all-clear from the Infosec team.

Please let me know if you have any questions.

Best wishes!
```

<p align="center">
   <img width="70%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/Communication_User.PNG>
</p>

**Tech/Eng Manager**

```
Hi ***! I hope you're having a great day,

I'm reaching out because of a possible security incident related to credentials identified by our Infosec team.

We identified that there has been wrongful activity using ***' AWS account, so we suspended all AWS permissions affected temporarily until we are 100% sure that every credential is safe.

We count on you to inform them about the incident and, also, advise them to keep the incident private until all-clear from Infosec.
Please let me know if you have any questions.

Best wishes!
```


<p align="center">
   <img width="70%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/Communication_Manager.PNG>
</p>

## 3. Generate new credentials
The last part of our incident solving activity is to generate new [credentials](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html) for the affected people.

**Generate a new key pair**

Use AWS console to [Create Key Pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html#having-ec2-create-your-key-pair)

1. **Communicate the Nubankers:** Send the keypair to the affected Nubankers via [Slack](https://slack.com/) direct message. Use the message pattern below:
2. instruct the Nubanker to update AWS keys wherever they are references (e.g., `.bash_profile`). One option is to use `nudev ./setupnu.sh`
https://github.com/nubank/nudev/blob/master/setupnu.sh or https://github.com/nubank/nu-setup
