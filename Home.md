***
<p align="center">
   <img width="20%" alt="Plug JS" title="Plug JS" src="https://github.com/tharibpereira/mywork/blob/main/imagem1.jpg.JPG">
</p>

# Welcome to CroctLand

The Croct platform is designed with great care and attention so that you, developer or not, can focus on building the product and no longer on expensive customization infrastructure. The main focus is to drive conversion, improve the user experience and increase engagement, considering that the marketing, product, and engineering teams use Croct to generate revenue with more targeted messages and to increase the customer's short-term life value.

Let's go through an overview of what is necessary to integrate your app into Croct's in the blink of an eye.

- [CQL - Contextual Query Language](https://github.com/tharibpereira/mywork/wiki/Home/_edit#cql---contextual-query-language)
- [Integrating with Croct ](https://github.com/tharibpereira/mywork/wiki#integrating-with-croct)
- [Implementation process](https://github.com/tharibpereira/mywork/wiki/Home/_edit#implementation-process)
- [Croct SDK for Java](https://github.com/tharibpereira/mywork/wiki#croct-sdk-for-java)

## CQL - Contextual Query Language 

CQL is an intuitive query language that allows anyone to query information and make decisions without dealing with code, data processing, or other complicated stuff. The design objective is that queries be human readable and writable, and that the language be intuitive while maintaining the expressiveness of more complex languages.

CQL makes it easy for everyone to write simple or sophisticated conditions in plain English in such a way that developers can use it directly in the code without any additional step. Its expressions are self-explanatory.

## Integrating with Croct 

The steps to integrate your application with Croct are common across all SDKs. Using Plug JS with Croct you can collect, manage, and consume real-time data to fuel personalized experiences. 

It's important to highlight that this integration demands `zero configuration`, so that the setup steps are no longer necessary; offers personalized experiences from static sites since `backend is no longer needed`; `fast queries` as the double-digit are in millisecond latency for real-time evaluations; facility to add and share new features via plugins with `fully extensible API`; `Type-Safe` method so typescript typings included, and, the last but not the least, `playground integration` meaning one-click to connect and no configuration needed.

_A single line of code gives you a fully-featured devkit for building natively personalized applications._

### Get Started with the Plug JS with Croct

We suggest using CodePen throughout the tutorial to let you play with the examples right in your browser.

To connect the playground with CodePen:

1. [Open the playground](http://play.croct.com/)
2. Click on the _"Don't have an API Key?"_ link to proceed in sandbox mode
3. Enter the URL `https://codepen.io/pen`
4. Click on _"Let's play!"_

_Note: You will typically use an API key to connect to your development, staging, or production environments in real cases, but you can also use a local URL, such as `https://localhost/myapp`._

It's your turn! Try evaluating the expression ```user is returning```. When clicking on the _Evaluate_ button, you will see the result at the bottom of the page, which is either `true` or `false` depending on whether it is the first time playing with this example.

To implement your first personalization feature click on the three-dots icon on the editor's top right corner and select _"Open in CodePen"_. Then, copy the code below and paste it into the HTML panel:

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
* [Gathering the information](https://github.com/tharibpereira/mywork/wiki/Home/_edit#gathering-the-information)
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
