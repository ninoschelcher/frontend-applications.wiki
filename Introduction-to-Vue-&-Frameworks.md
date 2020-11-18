For Frontend Applications i've decided to work with Vue just because I didn't really have a preference for React or Vue. I worked a tiny bit with Vue during my internship but that's not really in my head anymore.

# What is a framework?

Before frameworks existed, developers would make **libraries** for problems they faced in programming. These libraries could be shared with other people and help grow the web. Since then the web has grown a lot, a lot of complex websites are now being build for people to use. These modern complex interactive websites are called **web applications**. 

Now this is where frameworks come into play, these complex web applications are (mostly) being build with frameworks. A framework offers you opinions how software is gonna get built. Predictability in an application is very important because it allows software to scale to enormous sizes and still be maintainable by developers. Frameworks summarized basically means **'A tool to create an application with a reactive UI'**

- **A framework is opinionated** — The framework has it's own opinion on how to handle stuff like data etc.
- **A framework has a defined structure** — The framework has a defined structure, in Vue that is a template, script and style. This comes back in almost every file.
- **A framework abstracts Javascript** — 
- **A framework has pre-written JS code** — The frameworks has this pre-written code so you don't have to write a lot of code yourself.

# How does Vue work?

Vue is one of the frameworks that exists for web development. It's seen as the progressive javascript framework. Vue is really lightweight, simple and straightforward. It gives the user a lot of freedom because you can provide your own app structure. 

## Vue Features
Every framework offers a lot of features, so does vue. I've listed a few features/principles below.

### Components
Components are essentially reusable blocks of code in your project, they can be re-used an infinite amount of times. If you have a lot of the same features in your application you can turn them into a component that you can import in your files so you don't need to write the same code multiple times. For example you can create a component for headers, your navigation or feature blocks on your website and re-use them in different pages.

### Single Page Applications
The title pretty much already says what it means. A single page application allows a single web page act like a normal webpage with multiple pages. The upside of single page applications is that it does this without having to rebuild the whole page when the user goes to another page. This makes is way more efficient. This can be done with Vue Router.

### State management
State management is something that comes back in every framework. A state is an object that contains data, with user interaction that data needs to be changed, this is where state management comes in. More about State in [Lecture from Martijn](https://github.com/ninoschelcher/frontend-applications/wiki/Lecture-from-Martijn)
