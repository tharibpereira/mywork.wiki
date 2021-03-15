## Integrating with Croct 

The steps to integrate your application with Croct are common across all SDKs. We provide a variety of client, server, and mobile SDKs for you to use. To learn more about our SDK offerings, read Choosing an SDK.

Plug JS is the easiest way to collect, manage, and consume real-time data to fuel personalized experiences. 
A single line of code gives you a fully-featured devkit for building natively personalized applications.

- **Zero configuration.** No setup steps required.
- **No backend necessary.** Deliver personalized experiences from static sites.
- **Fast queries.** Double-digit millisecond latency for real-time evaluations.
- **Fully extensible API.** Easily add and share new features via plugins.
- **Type-Safe.** Typescript typings included.
- **Playground integration** One-click to connect, no configuration needed.

### Getting Started

> 🏖️ **Just for your convenience**  
> We will use CodePen throughout the tutorial to let you play with the examples right in your browser.

Follow the steps below to connect the playground with CodePen:

1. [Open the playground](http://play.croct.com/)
2. Click on the _"Don't have an API Key?"_ link to proceed in sandbox mode
3. Enter the URL `https://codepen.io/pen`
4. Click on _"Let's play!"_

<br />

<p align="center">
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

## Croct SDK for Java