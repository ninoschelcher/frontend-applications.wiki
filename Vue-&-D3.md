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
export default {
  name: "MapChart",
  props: ["chartData"],
  data() {
    return {
      showNormal: true,
      showCapacity: false,
    };
  },
  mounted() {
    let data = this.chartData; //The data that has been send from the other component can now be used as data
```
In the component that we send our data as props to is now available to use in this component. And with that data we can just let D3 do it's work and make a chart for us.

```javascript
  const width = 1200;
    const height = 700;

    this.projection = d3
      .geoMercator()
      .scale(150000)
      .center([4.88, 52.35])
      .translate([width / 2, height / 2]);

    this.pathGenerator = d3.geoPath().projection(this.projection);

    const map = d3
      .select("#map")
      .append("svg")
      .attr("width", width)
      .attr("height", height)
      .attr("preserveAspectRatio", "xMinYMin meet")
      .attr("viewBox", `0 0 ${width} ${height}`);

    const svg = d3.select("svg");
    const mapG = map.append("g");
    const dotG = map.append("g");
    const g = d3.selectAll("g");

    const zoom = d3.zoom().on("zoom", (d) => {
      g.attr("transform", d.transform);
    });

    svg.call(zoom);

    this.toolTip = d3
      .select("#map")
      .append("div")
      .attr("class", "tooltip")
      .style("opacity", 0);

    d3.json(geojson).then((data) => {
      const district = mapG.selectAll("path").data(data.features);
      district
        .enter()
        .append("path")
        .attr("d", (d) => this.pathGenerator(d))
        .attr("transform", `translate(0, 20)`)
        .attr("stroke", "#000000")
        .attr("fill", "none");
    });

    const dots = dotG
      .selectAll("circle")
      .data(data)
      .enter()
      .append("circle")
      .attr("transform", `translate(0, 20)`)
      .attr(
        "cx",
        (d) =>
          this.projection([d.coordinates.longitude, d.coordinates.latitude])[0]
      )
      .attr(
        "cy",
        (d) =>
          this.projection([d.coordinates.longitude, d.coordinates.latitude])[1]
      )
      .attr("r", "0");

    dots
      .transition()
      .duration(1500)
      .attr("r", "10")
      .attr("opacity", "1")
      .attr("stroke", "white")
      .attr("fill", "black")
      .attr("fill-opacity", "0.4")
      .attr("cursor", "pointer");

    dots.on("click", (d, data) => {
      this.toolTip
        .transition()
        .duration(500)
        .style("opacity", 0.9)
        .style("visibility", "visible");
      this.toolTip
        .html(
          "<strong>Name:</strong> " +
            data.name +
            "<br>" +
            "<strong>Capacity: </strong>" +
            data.capacity
        )
        .style("left", d.offsetX + "px")
        .style("top", d.offsetY + "px");
    });
```