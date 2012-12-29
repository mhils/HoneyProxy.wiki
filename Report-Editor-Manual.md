## Introduction
The _Report Editor_ is HoneyProxys most complex and powerful feature. 
**It allows you to analyze all captured traffic with custom JavaScript code.**
# User Manual
This section covers the basics of Report Generation. If you want to write your own analyze scripts, check out the [Editor Manual](#wiki-editormanual).

## Quick Start

The usage of the Report Generator is pretty much straightforward:

1. Capture some traffic (or load some saved flows).
2. Click on _Generate Report_ in the top navigation.
3. The Report View is split into two section. On the right, you can edit your current Report Script.
4. Use the Drop Down on the top right of the Report Editor to select your Report Script.
5. Click on _Generate Report_. The output should appear on the left.

## Report Gallery

To be done. Please open an issue if you wrote something cool.

# <a id="wiki-editormanual"/>Editor Manual

Whats missing here:
* Introduction
* Editor key shortcuts for autoformatting & code completion
* exposed vars, special flow and traffic keywords.
* links to dojo docs
* ...

# Examples

This snippet plots request and response size.

    require([
        "dojo/dom-style",
        "dojox/charting/Chart",
        "dojox/charting/themes/Claro",
        "dojox/charting/plot2d/ClusteredColumns",
        "dojox/charting/plot2d/Markers",
        "dojox/charting/axis2d/Default"
    ], function(domStyle, Chart, theme) {
        
        domStyle.set(outNode, {
            width: "100%",
            height: "300px"
          });
        
        // Define the data
        var requestSizes = traffic.map(function(t){return t.request.contentLength});
        var responseSizes = traffic.map(function(t){return t.response.contentLength});
     
        // Create the chart within it's "holding" node
        var chart = new Chart(outNode,{
          title: "Request / Response Size"
        });
     
        // Set the theme
        chart.setTheme(theme);
     
        // Add the only/default plot
        chart.addPlot("default", {
            type: "ClusteredColumns",
            markers: true,
            gap: 5
        });
     
        // Add axes
        chart.addAxis("x");
        chart.addAxis("y", { vertical: true, fixLower: "major", fixUpper: "major", max: 5000 });
     
        // Add the series of data
        chart.addSeries("Request Size",requestSizes);
        chart.addSeries("Response Size",responseSizes);
        
     
        // Render the chart!
        chart.render();
     
    });