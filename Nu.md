<p align="center">
   <img width="15%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/Image_1.png>
</p>

`Task 01`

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

**Generating new key pairs**

Use AWS console to [Create Key Pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html#having-ec2-create-your-key-pair)

1. Send a message to the Nubankers affected via [Slack](https://slack.com/) direct message. The message must have the new key pair generated and the steps on how to update the AWS key. 


**Users**

```
Hi ***,

The Nu Infosec team already mitigated any possible risk to our Nubankers. It was necessary to remove your credentials and generate new ones to make sure we are totally safe.

Your new key is: ***

Please, follow the steps below to update the key and have your access back.

1. We suggest you update the keys at your `.bash_profile` or any other place where your keys are required. 
2. Use the command [nudev ./setupnu.sh](https://github.com/nubank/nudev/blob/master/setupnu.sh), it's also likable to check [Nu setup](https://github.com/nubank/nu-setup)

If you need any support raise your hand :mão: and someone from our security team will contact you to help you.

Best Regards!
```

<p align="center">
   <img width="70%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/instructions_users.PNG>
</p>

**Tech/Eng Manager**

```
Hi ***,

The Nu Infosec team already mitigated any possible risk to our Nubankers. It was necessary to remove the credentials and generate new ones to make sure we are totally safe.

Find below the new keys to share with them.

*** new key is: ***
*** new key is: ***

Please, advise them to follow the steps below to update the key and have their access back.

1. We suggest you update the keys at your .bash_profile , or any other place where your keys are required.
2. Use the command nudev ./setupnu.sh and, it's also likable to check Nu setup

If you need any support raise your hand :mão: and someone from our security team will contact you to help you.

Best Regards!
```

<p align="center">
   <img width="70%" alt="Plug JS" title="Plug JS" src=https://github.com/tharibpereira/mywork/blob/main/instructions_manager.PNG>
</p>


***
`Task 02`

# Nu API 
The Nu API is organized to...



## The Nu API function

`public static void findNeedles (String haystack, String[] needles) {`

`public` is the access modifier of the main method. It has to be public so that the Java Runtime can execute this method. Remember that if you make any method non-public then it’s not allowed to be executed by any program, there are some access restrictions applied. So it means that the main method has to be public. Let’s see what happens if we define the main method as non-public. When java runtime starts, there is no object of the class present. That’s why the main method has to be `static` so that JVM can load the class into memory and call the main method. If the main method won’t be static, JVM would not be able to call it because there is no object of the class is present. Let’s see what happens when we remove static from the Java main method. Java programming mandates that every method provide the return type. Java's main method doesn’t return anything, that’s why its return type is `void`. This has been done to keep things simple because once the main method is finished executing, the Java program terminates. So there is no point in returning anything, there is nothing that can be done for the returned object by JVM. If we try to return something from the main method, it will give a compilation error as an unexpected return value. For example, if we have the main method like below. `findNeedles()` searches up to five words in an input argument string, count and log the number of occurrence(s) for each word. The method uses split function to split the given input argument string using following literals: \"\'\t\n\b\f\r

\" double quotes character
\' single quote character
\t tab space character
\n new line character
\b back space character
\f form feed character
\r carriage return character

Inputs:
This method uses the following input parameters:

`haystack`: string of any length
`needles`: array of words used to search against the text in the haystack

If `needles` (words) length is less than or equal to five, the method logs the search words along with the number of occurrences from a `haystack` (sentence) as shown below:
* needles[0]: number of occurrences
* needles[1]: number of occurrences

If `needles` (words) length is greater than five, method logs following error message: 

> “Too many words!”

## Calling the API Method

This method requires an input string: `haystack` and an array of search words: `needles`

```
String[] needles = {"hello", "there", "mac", "one", "123"};
String haystack = "hello there hello! There is an apple macbook";
findNeedles(haystack, needles);
```

## Limitations

* This method can only accept five or fewer search arguments (words). If else, an error message will be logged in the console.
* Input arguments with punctuation are recognized as different words. For example, “Hello” and “Hello!” are considered two different words.
* Input arguments are case-sensitive. For example, “There” and “there” are considered two different words.

```
public static void findNeedles(String haystack, String[] needles) {
if (needles.length > 5) {
   System.err.println("Too many words!");
  } else {
   int[] countArray = new int[needles.length];
   for (int i = 0; i < needles.length; i++) {
    String[] words = haystack.split("[ \"\'\t\n\b\f\r]", 0);
     for (int j = 0; j < words.length; j++) {
      if (words[j].compareTo(needles[i]) == 0) {
       countArray[i]++;
      }
     }
    }
    for (int j = 0; j < needles.length; j++) {
     System.out.println(needles[j] + ": " + countArray[j]);
    }
   }
 }
```

