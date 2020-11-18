# Components 
A component is a reusable block of code in your project. You can make a component for your header on your page or other stuff like that. There are a few different ways to make components, I've chosen to stick with the Single File Component (SFC) style so the components are all nice and split up and not stacked up in the same file.

### What does a Component look like?
A component is made out of 3 parts which I already know from HTML usage:
- **Template**: Vue uses a HTML based template syntax which allows me to declaratively bind rendered dom to the underlying component instance's data. You can basically write HTML within these tags that's gonna be rendered on the page.
- **Script**: A script tag in Vue is like any other script tag, you can write Javascript within them. They always start with `export default {`
- **Style**: A style tag is also used to declare any form of styling for your template, this can be done scoped so it only works on this component or globally.

What I've done within my template tag is make a `<p>` tag with a for loop thats gonna loop over an array of objects I've made in my script tag. Within the `<p>` tag I used `{{subject.text}}` to render the items from the array.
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

# State Management