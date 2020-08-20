## Can a Line or Bar content item contain more than one dataset?
Yes. 

## Can a Page content item contain more than one Bar or Line chart?
Yes.

## Why are simple data like Labels and Data Points modeled as components?
Using components for column labels and data points allows content editors to flexibly add any number of those types to a chart. Since a single chart may contain multiple data sets, there may be situations in which one data set has more data points and columns than another one in the same chart.

**Example:**
In a chart comparing last years' sales data to this years' might have twelve months of last years' data compared to eight months of this years' data.

## How come I cannot add more Pages to this sample?
This sample aims to showcase the use of ChartJS and Kontent rather than addressing React routing and React implementation details.

## I don't want to use React.  Can I use this in a different framework?
Yes.

The underlying functionality is built with JavaScript and the Kontent JavaScript SDK in the [js](https://github.com/kentico-michaelb/kontent-charts/tree/master/src/js) directory, [Models](https://github.com/kentico-michaelb/kontent-charts/tree/master/src/Models) directory, and [itemResolver](https://github.com/kentico-michaelb/kontent-charts/blob/master/src/itemResolver.js). Apart from the bundling provided by Create React App, only _calling_ the Delivery API and mentioned JavaScript is done from the React components [PageView](https://github.com/kentico-michaelb/kontent-charts/blob/master/src/PageView.js#L15) and [Chart](https://github.com/kentico-michaelb/kontent-charts/blob/master/src/Chart.js#L16). 

## How can I add more features to my bar or line charts?
Options for extending chart functionality can be seen in the [ChartJS documentation](https://www.chartjs.org/docs/latest/general/). Options can be added or removed to the [CustomChart class](https://github.com/kentico-michaelb/kontent-charts/blob/master/src/Models/CustomChart.js), [Dataset class](https://github.com/kentico-michaelb/kontent-charts/blob/master/src/Models/DataSet.js), or directly to the [ChartJS Chart class](https://github.com/kentico-michaelb/kontent-charts/blob/master/src/js/showCustomChart.js) depending upon where the option needs to appear in the ChartJS Chart properties.