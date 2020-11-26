# Cheeky chart without D3

At one of the slides on my page I have a selfmade bar chart without D3. I thought this would be a nice component to make a wiki page about because it really helped me to understand Vue more. I decided to make this chart with normal HTML and Javascript because I thought it would be easier to do with the time I had left.

## Getting the Data

Just like making the D3 chart, we have to send data with the component as a prop. I basically use the same logic as in that function.

**Comparison.vue**

```Vue
<section>
    <Headings :level="2"
      >How much <span>bike</span> capacity <span>potential</span> is
      there?</Headings
    >
    <Subtitle msg="Now how many bikes would replace the cars?" />
    <BarChart v-if="isDataLoaded" :chartData="chartData" />
  </section>
```
In the template we have a component that will only show if the data arrived and was send to the component. We use a function for that which will fetch the data. That function is explained under the code under this text.

```javascript
data() {
    return {
      chartData: [],
      isDataLoaded: false,
    };
  },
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

When the lifecycle hook created gets triggered, a function triggers that will fetch the data and give 2 variables new values. If these values have been changed, the component will start making the chart. We have to make a method to fetch the data because its async and will still need an await. Otherwise it would just be a pending promise.

## Building the 'chart'
In the component we start building the chart, we do this by text interpolation. We literally 'inject' the data into the dom which works really nice.

**BarChart.vue**

```Vue
 <div id="bars">
    <div>
      <div class="info">
        <img src="@/assets/barcar.svg" />
        <p>= 1000 car spots</p>
      </div>
      <div class="imgwrapper">
        <img
          src="@/assets/barcar.svg"
          v-for="carAmount in countCars"
          :key="carAmount"
          id="car"
        />
      </div>
      <h3 class="amounts">{{ carAmount }} + Car Spots</h3>
    </div>
```

These are the 2 bars that will be filled with data. They are split into 3 parts. Some sort of legend that will show for how many items one image stands for. In this case represents one image 1000 cars. The magic then happens within the `imgwrapper` It will render images based on how many times a certain values can fit in the other one. In this case it will render 13 images, these variables will be explained later.

```vue
    <div>
      <div class="info">
        <img src="@/assets/bike.svg" />
        <p>= 1000 bike spots</p>
      </div>
      <div class="imgwrapper">
        <img
          src="@/assets/bike.svg"
          v-for="bikeAmount in countBikes"
          :key="bikeAmount"
          id="bike"
        />
      </div>
      <h3 class="amounts">{{ bikeAmount }} + Potential Bike Spots</h3>
    </div>
  </div>
```
This HTML is basically the same as the other one I explained, we just use different variables to base the amount of images on.

For the logic we obviously have the props that we want to use in our bar chart. We also declare a few variables that we want to use for our DOM elements since we want to base these on actual data. At 'registration' these variables are all empty because we will add values to them later.

```javascript
<script>
export default {
  name: "BarChart",
  props: ["chartData"],
  data() {
    return {
      carAmount: Number,
      bikeAmount: Number,
      countCars: Number,
      countBikes: Number,
      data: Array,
    };
  },
```

So, now that we have declared the variables that we want to use its time for the mounted lifecycle to do its job. First we set the data that came in to a new variable. After that I used a reduce to create a function that will count the capacity of the data that came in. Then the 2 other variables are the reduced values divided by 1000 because we want to show the images based on how many times 1000 fits in the overall capacity of the cars & bikes. We need to use this because that way we can speak to the variables that are within the data object.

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
};
</script>
```
This actually works really nice, when I change the variable in cleaning up data to another area code it will update the chart with new values of that city.

## Result
Im really happy with the final result of the bar chart because its exactly like how the image looked that I made in the first case. It would probably be better to do this in D3.

![barchart](https://github.com/ninoschelcher/frontend-applications/blob/main/wiki-media/barchart.png)