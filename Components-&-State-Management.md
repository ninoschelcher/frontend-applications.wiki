# Components 
A component is a reusable block of code in your project. You can make a component for your header on your page or other stuff like that. There are a few different ways to make components, I've chosen to stick with the Single File Component (SFC) style so the components are all nice and split up and not stacked up in the same file. All the components are also in a separate directory called `components` so all the components are together in one directory.

### What does a Component look like?
A component is made out of 3 parts which I already know from HTML usage:
- **Template (Output)**: Vue uses a HTML based template syntax which allows me to declaratively bind rendered dom to the underlying component instance's data. You can basically write HTML within these tags that's gonna be rendered on the page.
- **Script (Functionality)**: A script tag in Vue is like any other script tag, you can write Javascript within them. They always start with `export default {`
- **Style (Style)**: A style tag is also used to declare any form of styling for your template, this can be done scoped so it only works on this component or globally.


What I've done within my template tag is make a `<p>` tag with a for loop thats gonna loop over an array of objects I've made in my script tag. Within the `<p>` tag I used `{{subject.text}}` to render the items from the array.

**Subject.vue**

```vue
<template>
 <p v-for="subject in subjects" :key="subject">{{subject.text}}</p>
</template>
```
The next part of the component is within the script tag. It always starts with `export default` so we can import the component in other files and re-use it. We then use `data()` and return something after which is the array of objects that we used to render into our `<p>` tags.
```vue
<script>
export default {
    data() {
        return {
            subjects: [
                { text: 'Functional Programming' },
                { text: 'Front-end Data' },
                { text: 'Front-end Applications' }
            ]
        }
    }
};
</script>
```
The less exciting thing is the style tag where I said the p tags need to be white so they are more visible.
```vue
<style scoped>
 p {
     color:#fff;
 }
</style>
```

### How to get the Component on your page?
Now that the component exists in it's own file it would be nice to actually import it and use it on our page, this is done in the main file which probably is `App.vue` 


The first step is the import the component into the file. That's done with a simple import from the file in the components directory. After that the same proces needs to be repeated which is also in the component file and that is the export default. Now this time we have to tell Vue that we want to take the component with us when mounting the vue application with `components: { Subjects }`.

**App.vue**

```vue
<script>
import Subjects from './components/Subjects'

export default {
  name: "App",
  components: {
    Subjects
  }
};
</script>
```

The component is imported into the file but not 'injected' in the document yet. The component needs to be placed within the template tags so it gets rendered into the DOM. That's easily done with `<Subjects />` within the template tags.
```vue
<template>
  <div>
    <Subjects />
  </div>
</template>

```
The final result will be 3 p tags with the data from the array of objects that I made.

![](https://github.com/ninoschelcher/frontend-applications/blob/main/wiki-media/componentexample.png)

# State 
Local State is something that occurs in every component, it's called local state because its only visible in that component. That state is kept between the `data()`tag, this tag is usually used for storing information about the current interface that a user is seeing. In one of my own components I've used local state to show different 'states' based on the interaction from a user.

```vue
   <div>
      <transition name="fade" mode="out-in">
        <img key="1" id="first" v-if="show" src="../assets/spot1.svg" />
        <img key="2" v-else src="../assets/spot2.svg" />
      </transition>
    </div>

    <button v-if="show" v-on:click="show = !show">Show comparison</button>
    <button v-else v-on:click="show = !show">Show single spot</button>

```
At the bottom we have a button that will show if `show = true` When we click the button, show will be set to false. Because we also have a conditional directive on our images and button it will now show the other button and image because they show if `show = false`. This probably could've been done in a nice function to switch between the two but this was easier for me to understand and implement.

```javascript
data() {
    return {
      show: true,
    };
  },
```
To always show the first button we have to set show to true. When we set this to false the other set of images and buttons will show.

This is generally nice to use for small things that only happen in that component. When you have a bigger application where you data to get passed through to different components you need better state management which you can accomplish with Vuex.


