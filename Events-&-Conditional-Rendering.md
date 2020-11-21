# Conditional Rendering

There are a lot of different concepts in Vue. 2 of them that are interesting to look at are events combined with conditional rendering. In my datastory I have a page where I compare bikes and cars on a parking spot. Through interaction I would like to conditionally show content based on the interaction from a user. The component looks like this.

```vue
<template>
  <div>
    <transition name="fade" mode="out-in">
      <img key=1 id="first" v-if="show" src="../assets/spot1.svg" />
      <img key=2 v-else src="../assets/spot2.svg" />
    </transition>
  </div>
```
The first part of the component is a div with 2 different images. Within that div I've made placed the images in a transition tag which I can use to transition the change between images. With the setting `mode="out-in"` we tell Vue that it has to use the mode out-in which means the transition will be smooth and show the new image when the other is faded out. 

Now the logic is on these images, the first one that I always want to show first has the `v-if="show"` tag which means it will display when the variable show is on true. When it's not true it will show the next images.

```javascript
export default {
  name: "ParkingSpot",
  data() {
    return {
      show: true,
    };
  },
```

# Events

So, the image only displays when `show` is on true, I've told the component to always set `show` on true. When I set this to false it will take the `v-else` and show the other image.

```vue
  <button @click="show = !show">Show comparison</button>
</template>
```

To trigger this action Vue has really nice event handling to change these images. Within the button we can use `@click` to change a variable. In this case we change `show` to false when clicking the button. This will trigger the `v-else` condition that will now transition and show the other image. When clicking the button again it will show the other image. 

Another way to do this would be to trigger a function and change the variable in there. But because it's such a small action it would be a good thing to just change it within the button.
