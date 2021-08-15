# Leakage of AWS credentials

Learn how to make sure an attack on the website or app is not happening.

The first step is to remove all permissions from the affected AWS user but taking great care to not cancel their credentials. To do so, use the command `nu sec iam show group infosec-permissions-admin` to find a person with the ability to administer IAM permissions and ask this person to execute `nu iam disallow <user> Source` to remove all inline policies from the affected IAM user and then `nu sec iam show <user>` `nu sec iam remove <user> <groups>` to find all IAM groups for the affected user, and remove the user from all groups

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