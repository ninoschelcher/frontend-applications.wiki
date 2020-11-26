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
The lifecycle mounted is called after the DOM has been rendered/mounted. This means you can have access to the DOM elements and manipulate it. I generally used this the most for my D3 chart. As I stated above the function that gets the data is invoked at `created()` and the return of that function is being passed through the component as a prop. The mounted lifecycle hook in the child component looks like this.

```javascript
  mounted() {
    const data = this.chartData;
    this.data = data;

    const countCars = (accumulator, item) => {
      return accumulator + item.capacity;
    };

    this.carAmount = data.reduce(countCars, 0);
    this.bikeAmount = this.carAmount * 6;
    this.countCars = Math.floor(this.carAmount / 1000);
    this.countBikes = Math.floor(this.bikeAmount / 1000);
  },
```

So when the data arrives in the child component we transform it in the mounted lifecycle hook. These values are then injected into the DOM.

```vue
    <div>
      <div class="info">
        <img src="../../assets/barcar.svg" />
        <p>= 1000 car spots</p>
      </div>
      <transition name="fade" mode="out-in">
        <div class="imgwrapper">
          <img
            src="../../assets/barcar.svg"
            v-for="carAmount in countCars"
            :key="carAmount"
            id="car"
          />
        </div>
      </transition>
      <h3 class="amounts">{{ carAmount }} + Car Spots</h3>
    </div>
```