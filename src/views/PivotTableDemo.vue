<script setup>
import { PTDMain } from "@pivottabledev/vue";

const state = {
  id: "ptd-state",
  dataset: {
    dataSource: {
      // Step 4.a. Specify the URL of your PivotTableDev server
      url: "wss://demo.pivottable.dev",
      // Uncomment the line below to connect to your local PivotTableDev server
      // url: "ws://localhost:9501",
      // Step 4.b. Specify the name of your data source
      name: "StateNames",
    },
  },
  slice: {
    rows: [
      {
        fieldName: "Year",
      },
      {
        fieldName: "Gender",
      },
      {
        fieldName: "Name",
      },
    ],
    values: [
      {
        fieldName: "Count",
        aggregation: "sum",
      },
    ],
    columns: [
      {
        fieldName: "State",
      },
    ],
  },
};
</script>

<template>
  <div className="text-wrap">
    <h1 className="page-title">PivotTableDev</h1>
    <p>
      The pivot table below is connected to our demo server and
      displays the 150MB dataset with 5.6M records of US kids' naming trends&nbsp;(1910-2014).
    </p>
    <p>Check out how to add PivotTableDev to your project:</p>
  </div>
  <ol className="steps-list">
    <li data-index="01">
      <a
        href="https://www.pivottable.dev/doc/vue/install-pivottabledev-server"
        target="blank"
        >Install the PivotTableDev server</a
      >
    </li>
    <li data-index="02">
      <a
        href="https://www.pivottable.dev/doc/vue/embed-pivottabledev-ui"
        target="blank"
        >Embed the PivotTableDev UI</a
      >
    </li>
    <li data-index="03">
      <a
        href="https://www.pivottable.dev/doc/vue/supported-data-sources"
        target="blank"
        >Feed your data</a
      >
    </li>
  </ol>
  <div className="pivot-container">
    <PTDMain :state="state" />
  </div>
</template>
