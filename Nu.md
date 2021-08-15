# Leakage of AWS credentials

Learn how to to make sure an attack to the website or app is either contained or prevented.

Procedure
1. Remove all permissions from affected AWS user without revoking credentials:
a. Find a person with the ability to administer IAM permissions:
b. nu sec iam show group infosec-permissions-admin
c. Ask them to remove all inline policies from the affected IAM user
d. nu iam disallow <user> Source
e. Ask then to find all IAM groups for the affected user, and remove the user from all
groups
f. nu sec iam show <user>
g. nu sec iam remove <user> <groups>
2. Communicate to relevant stakeholders
3. Send Slack message to affected user
a. "Your AWS permissions has been temporarily suspended pending an investigation
into a possible compromise. If you have questions about this, please get in touch with.
Please keep the incident private until all clear from Infosec"
4. Send Slack message to Tech Manager/Eng Manager's person via their Slack profile
a. "There has been wrongful activity using this engineer's AWS account, please inform
them that permissions associated with it have been temporarily blocked. Direct them to
further understand the incident . Please advise them to keep the incident private until
all clear from Infosec"
5. Revoke the affected AWS credentials:
A security incident related to the leakage of AWS credentials has been identified by Infosec.
An Incident Lead, determined by Infosec, is articulating the steps below to make sure an
attack is either contained or prevented. The context of the leaked key may or may not be
known.
6. Find a person with the ability to administer IAM permissions:
a. nu sec iam show group infosec-permissions-admin
7. Ask them to disable/delete the affected credentials using the AWS console
8. Generate new credentials
9. Generate a new keypair via AWS console
10.Send keypair to affected Nubanker via Slack direct message 11. Along with the key pair,
instruct the Nubanker to update AWS keys wherever they are references (e.g., .bash_profile).
One option is to use nudev ./setupnu.sh