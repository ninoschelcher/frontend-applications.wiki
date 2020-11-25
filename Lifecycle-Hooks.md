# Lifecycle Hooks

There are a wide amount of lifecycle hooks that can be used within Vue. Every component goes through multiple initialization steps before its created. Lifecycle hooks allow you to run specific functions at different stages of your application. I've listed the lifecycle hooks I used in my application below and explain how I used them.

## Created 
The lifecycle created is called synchronously after the component instance has been created. What this means is that it finished processing options such as data observation and computed properties. This phase comes before the mounted phase. I've used `created()` to fetch the data from another file which is passed as a prop to the functions that build charts.

```javascript
created() {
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

Because we need this data before the component gets mounted it's a nice lifecycle method to put this code in.

## Mounted
The lifecycle mounted is called after the DOM has been rendered/mounted. This means you can have access to the DOM elements and manipulate it. I generally used this the most for my D3 chart.