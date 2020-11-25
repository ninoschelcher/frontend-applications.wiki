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

### v-on:click

### v-model

### v-if

### v-for


## Custom Directives