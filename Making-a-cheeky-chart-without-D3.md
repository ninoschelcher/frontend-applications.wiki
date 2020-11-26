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
In the template we have a component that will only show if the data arrived and was send to the component. We use a function for that which will fetch the data.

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

When the lifecycle hook created gets triggered, a function triggers that will fetch the data and give 2 variables new values. If these values have been changed, the component will start making the chart.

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
These are the 2 bars 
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

## Result