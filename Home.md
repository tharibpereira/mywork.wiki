***
<p align="center">
   <img width="20%" alt="Plug JS" title="Plug JS" src="https://github.com/tharibpereira/mywork/blob/main/imagem1.jpg.JPG">
</p>

# Welcome to CroctLand

The Croct platform is designed with great care and attention so that you, developer or not, can focus on building the product and no longer on expensive customization infrastructure. The main focus is to drive conversion, improve the user experience and increase engagement, considering that the marketing, product, and engineering teams use Croct to generate revenue with more targeted messages and to increase the customer's short-term life value.

Let's go through an overview of what is necessary to integrate your app into Croct's in the blink of an eye.

- [Integrating with Croct ](https://github.com/tharibpereira/mywork/wiki#integrating-with-croct)
- [Implementation process](https://github.com/tharibpereira/mywork/wiki/Home/_edit#implementation-process)
- [Croct SDK for Java](https://github.com/tharibpereira/mywork/wiki#croct-sdk-for-java)
- [Developer tools](https://github.com/tharibpereira/mywork/wiki/Home/_edit#developer-tools)
- [CQL - Contextual Query Language](https://github.com/tharibpereira/mywork/wiki/Home/_edit#cql---contextual-query-language)

## Integrating with Croct 

The steps to integrate your application with Croct are common across all SDKs. Using Plug JS with Croct you can collect, manage, and consume real-time data to fuel personalized experiences. 

It's important to highlight that this integration demands `zero configuration`, so that the setup steps are no longer necessary; offers personalized experiences from static sites since `backend is no longer needed`; `fast queries` as the double-digit are in millisecond latency for real-time evaluations; facility to add and share new features via plugins with `fully extensible API`; `Type-Safe` method so typescript typings included, and, the last but not the least, `playground integration` meaning one-click to connect and no configuration needed.

> #### Food for Thought
> A single line of code gives you a fully-featured devkit for building natively personalized applications.

#### Get Started with the Plug JS with Croct

> 🏖️ **Just for your convenience**  
> We will use CodePen throughout the tutorial to let you play with the examples right in your browser.

Follow the steps below to connect the playground with CodePen:

1. [Open the playground](http://play.croct.com/)
2. Click on the _"Don't have an API Key?"_ link to proceed in sandbox mode
3. Enter the URL `https://codepen.io/pen`
4. Click on _"Let's play!"_

<br />

<p align="left">
    <img src="https://user-images.githubusercontent.com/943036/99390593-a8242780-28b7-11eb-8966-761aea2b3b3d.gif" alt="Connecting" title="Connecting" width="600" />
</p>

> 💡️ **Hint**  
> You will typically use an API key to connect to your development, staging, or production environments in real cases,
> but you can also use a local URL, such as `https://localhost/myapp`.

Now, try evaluating the expression below:

```
user is returning
```

After clicking on the _Evaluate_ button, you will see the result at the bottom of the page, which is either `true` or 
`false` depending on whether it is the first time playing with this example.

Let's now implement our first personalization feature. Click on the three-dots icon on the editor's top right corner 
and select _"Open in CodePen"_. Then, copy the code below and paste into the HTML panel:

```html
<button onclick="hey()">👋 Say hey</button>

<script>  
  function welcome() {
    if (confirm('Welcome! Do you want to take a look at our quick start guide?')) {
      window.open('https://croct.link/plug-js/quick-start');
    }
  }
  
  function welcomeBack() {
    if (confirm('Welcome back! How about joining us on Slack this time?')) {
      window.open('https://croct.link/community');
    }
  }
  
  function hey() {
    croct.evaluate('user is returning')
       .then(returning => returning ? welcomeBack() : welcome()); 
  }
</script>
```

Try clicking _"👋 Say Hey"_, and you should see a personalized greeting.

🎉 **Congratulations!** You have successfully implemented your first personalization feature using Croct. For a more 
in-depth walk-through, check out our [quick start guide](docs/quick-start.md). 

## Implementation process

<p align="center">
   <img width="60%" alt="Plug JS" title="Plug JS" src="https://github.com/tharibpereira/mywork/blob/main/Implementation_process_2.JPG">
</p>

The implementation process consists of: 
* [Gathering Data](https://github.com/tharibpereira/mywork/wiki/Home/_edit#gathering-the-information)
* [Defining your Audience](https://github.com/tharibpereira/mywork/wiki/Home/_edit#defining-your-audience)
* [Implementing the Personalization](https://github.com/tharibpereira/mywork/wiki/Home/_edit#the-last-step-is-actually-implementing-the-personalization-and-eventually-the-tracking-to-measure-the-results)

### Gathering the information
Gather the information will fuel the personalization engine. It means that it's time to acquire knowledge and to support the planning of Croct's work to become more fully inclusive. It is important to look at available facts and stakeholder perspectives to understand the purpose of what you are working at. 

Righ! You have the information, but what do I do with it? 

More important than gathering the information is analyzing it. The results from your information-gathering work will require some interpretation of the data, especially in regards to the stakeholder perspectives.

### Defining your audience
Developing a clear understanding target audience may be the most important thing you do. Your target audience informs all elements of your work strategy.

The kick-off is asking the following questions:

> **Who do I want to reach?**
> Whatever the purpose of your public engagement activities, it is important to define which groups you want to reach. The more tightly these are defined, the easier it will be to develop activities that are relevant, enjoyable and use appropriate communication styles.

> **Why do I want to reach them?**
> Consider your motives and why you feel this group should be targeted. Knowing why you want to reach a particular group can provide insights that will help develop an effective event.

> **Why should they be interested in my activity?**
> Successful events rely on finding a spark or point of relevance that engages the audience. Consider why a particular group would be interested in your findings – this will help you tailor your event to their interests and needs. 

### Implementing the Personalization

To understand the implementation process, check out the next section [Croct SDK for Java](https://github.com/tharibpereira/mywork/wiki/Home/_edit#croct-sdk-for-java).

## Croct SDK for Java

### Installation

There are two ways to install the Croct SDK: 

#### NPM

The recommended way to install the SDK is via [NPM](https://npmjs.com). It pairs nicely with module bundlers such as 
Webpack or Browserify and includes Typescript typings.

In most cases, it should be as simple as running the following in your project:

```sh
npm install @croct/plug
```

Then, call [`croct.plug`](docs/plug.md#plug) passing the App ID to initialize the SDK:

```js
import croct from '@croct/plug';

croct.plug({appId: '<APP_ID>'});
```

#### Script Tag

To install the SDK as a script tag, add the following line to the `<head>` tag of your site on any pages you plan to use the SDK to personalize or track events:

```html
<script src="https://cdn.croct.io/js/v1/lib/plug.js?appId=<APP_ID>"></script>
<script>croct.plug();</script>
```

You should replace the `<APP_ID>` placeholder with the respective App ID. For more information about the available options, see [`croct.plug`](docs/plug.md#plug).

### Testing

Before running the test suites, the development dependencies must be installed:

```sh
npm install
```

Then, to run all tests:

```sh
npm test
```

### License

This project is released under the [MIT License](LICENSE).

## Developer tools


## CQL - Contextual Query Language 
programming language for non-developers

It's an intuitive query language that allows anyone - even those who never touched code before - to query information and make decisions without dealing with code, data processing, or other complicated stuff.
For example, page's title is a valid CQL expression that tells you the title of the page the user is currently viewing. Similarly, user's name will tell you the name of the user using your app. Simple as that.
So it's like SQL, but for non-developers?
You could say that, yes.

CQL makes it easy for everyone to write simple or sophisticated conditions in plain English in such a way that developers can use it directly in the code without any additional step.

# CQL expressions are self-explanatory
user's age is greater than 18
The example above shows a boolean expression, meaning that the result will be either true or false depending on whether the user is older than 18 or not.

For developers, CQL serves as an abstraction layer between the application and the underlying personalization infrastructure:

user is returning and location's state is "California"
In the previous example, note that there are multiple ways for obtaining the visitor's location, such as the IP address or GPS coordinates. Although GPS coordinates provide more accurate information than the IP address, it depends on the user granting permission to the application to use the location service.

That's where CQL shines. You define the business rules, and the personalization engine takes care of the tedious work for you, such as managing permissions and selecting the best location source in the previous example.

Plus, it opens up new horizons for connecting 3rd party data providers to your personalization data layer:

# Score synchronized with your CRM
user's score

# Verified using your anti-fraud solution of choice
user is a fraud
Things get even more powerful when you realize that you can use the same context to run machine learning models in real-time. You will soon be able to perform AI-powered evaluations like the following:

# It doesn't seem as complex as designing, training, and running ML models, does it?
user is churning
Because it is textual, you can use the same expression everywhere: straight in the code, playground, WordPress, or any other platform integrated with Croct.

In the next sections, we will explore how we can use CQL to craft personalized user journeys that inspire long-term, value-driven customer relationships.
