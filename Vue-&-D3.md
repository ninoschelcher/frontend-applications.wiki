# Vue & D3
At some point I had to implement D3 into my project. There were different way to implement that, on friday of the first week I sort of implemented it but wasn't really happy with that. Luckily Robert gave a lecture about a way to implement D3 into Vue which worked really well. I'll show how I applied that way to my own project.

## 'Pulling' the data and sending it as props
On my first attempt I pulled the data and build my map in one component which wasn't the way I wanted. Something that Robert showed is how to send the data as a prop with the component and then build it. This way you didn't have to put everything in one component. Lets see what it looks like.

**Map.vue** 

```javascript
data() {
    return {
      chartData: [],
      isDataLoaded: false,
    };
  },
  mounted() {
    this.getData();
  },
  methods: {
    async getData() {
      const data = await fetchData();
      this.chartData = data;
      this.isDataLoaded = true;
    },
  },
```
We'll start with the logic within the script tag. In the data option we declare a empty array called `chartdata` and `isDataLoaded` which is on false. When the component is mounted the function `getData()` is gonna run. The async function then waits for the data to come in and puts it in the variable `chartData` and puts the variable `isDataLoaded` on true. This was a bit of a work around for me because my function that transforms all the data is async. If it wasn't async I could've just put `chartData: fetchData()` into my data option and it would've worked. 

**Map.vue**

```vue
<template>
  <section>
    <Headings :level="2">
      <span>Where</span> are the
      <span>parking garages</span> currently?</Headings
    >
    <p>Where are they located all over Amsterdam?</p>
    <MapChart v-if="isDataLoaded" :chartData="chartData" />
  </section>
</template>
```

The HTML from the component looks like this. As you can see we call the component `MapChart` with a `v-if` and the prop `:chartData`. I explained in the text above that I set the variable `isDataLoaded` on true when we had to wait for the data to come in. When I don't implement this something called a race condition happens, the map gets created before the data comes in. With this variable I tell the component to create when it's sure that the data arrived from the function. Because we put `:chartData="chartData"` it's possible to access this data in the component that's been called.

## Building the map
We now told the parent component to 'create' the component for the map with the data that it got from another function. 

**MapChart.vue**

```javascript
props: ["chartData"],
data() {
    return {
      isActive: true,
    };
  },
  mounted() {
    let data = this.chartData; //The data that has been send from the other component can now be used as data
```
In the component that we send our data as props to is now available to use in this component. And with that data we can just let D3 do it's work and make a chart for us.
