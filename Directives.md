# Directives

Directives are an interesting concept in Vue. These directives are 'commands' that you can attach to your DOM elements in your component. Vue directives are pre-fixed with `v-`. You generally want to use these directives if you want to control behavior on an element.

### v-bind
With v-bind we can dynamically toggle classes on elements.
```vue
<div>
<button @click="isActive = true" v-bind:class="{ active: !isActive }">Activate Me!</button>
</div>
```
We have a button that gets the class binded to it called `active`, when clicking the button the class gets activated to true which will show styling.

```javascript
data: {
  isActive: false,
}
```

### v-on:click & v-if
v-on allows the user to attach event listeners to an element. `v-on:click` can be used to do that. We can trigger functions with it or run functions.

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

### v-model
v-model is good for two-way binding between a form input and app state. This is a directive I didn't really came across in my application.

```vue
div id="two-way-binding">
  <p>{{ message }}</p>
  <input v-model="message" />
</div>
```
In the HTML we bind message to the p element and we set the v-model on message. When updating the form input, the p element gets updates as well in real time. 

```javascript
data() {
    return {
      message: 'Hello Vue!'
    }
  }
```

### v-for


## Custom Directives