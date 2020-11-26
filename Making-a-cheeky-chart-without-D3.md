# Cheeky chart without D3

At one of the slides on my page I have a selfmade bar chart without D3. I thought this would be a nice component to make a wiki page about because it really helped me to understand Vue more. I decided to make this chart with normal HTML and Javascript because I thought it would be easier to do with the time I had left.

## Getting the Data

Just like making the D3 chart, we have to send data with the component as a prop. I basically use the same logic as in that function.
**Comparison.vue***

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

When the lifecycle hook created gets triggered, a function triggers that will fetch the data and give 2 variables new values. If these values have been changed, the component will start making the chart.
```

## Building the 'chart'