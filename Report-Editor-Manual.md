The _Report Editor_ is HoneyProxys most complex and powerful feature.  
It allows you to analyze all captured traffic with custom JavaScript code.

![Report Editor Screenshot](http://honeyproxy.org/img/release-dubai-full.png)

## User Manual
This section covers the basics of Report Generation. If you want to write your own report scripts, check out the [Editor Manual](#wiki-editormanual).

### Quick Start

The usage of the Report Generator is pretty much straightforward:

1. Capture some traffic (or load some saved flows).
2. Click on _Generate Report_ in the top navigation.
3. The Report View is split into two section. On the right, you can edit your current Report Script.
4. Use the Drop Down on the top right of the Report Editor to select your Report Script.
5. Click on _Generate Report_. The output should appear on the left.

### Report Gallery

To be done. Please open an issue if you wrote something cool.

## <a id="wiki-editormanual"/>Editor Manual

The Report Editor basically contains JS code that gets executed when you generate a report. Here's what you need to know:

###JS environment variables

<dl>
<dt>outNode</dt>
<dd>
	{ HTMLDivElement }<br>
	Output DOM Node on the left.
</dd>

<dt>traffic</dt>
<dd>
	{ <a href="http://backbonejs.org/#Collection">Backbone.Collection</a> } <br>
	Collection containing all flows (=request+response obj). <br>
	<b>Take care:</b> You are not working on a copy.<br>
	<b>Protip:</b> When handling single flows, use "flow" as your variable name.<br>
	<code>flow.</code> + Ctrl-Space opens auto completion. You can view all attributes this way.
</dd>

<dt>detailView</dt>
<dd>
	{ Object }<br>
	The detailView object allows you to show flow details:<br>
	<code>detailView.show(Flow flow)</code> - Show the detail view for the given flow.<br>
	<code>detailView.hide()</code> - Hide the detail view.<br>
</dd>

<dt>require</dt>
<dd>
	{ function(deps,func) } <br>
	<a href="http://dojotoolkit.org/">Dojo Toolkit</a> AMD Loader (1.8)<br>
	Your report script can require other JS files in the Report Scripts directory. Just use <code>require(["ReportScripts/dep"],...);</code>.
</dd>

<dt>_</dt>
<dd>
	<a href="http://lodash.com/">Lodash</a> JavaScript Library (<a href="http://underscorejs.org/">UnderscoreJS</a> replacement)
</dd>

<dt>$</dt>
<dd>
	<a href="http://jquery.com/">jQuery</a>
</dd>
</dl>

### Editor Hotkeys:
**Ctrl-Space:** Autocomplete  
**Ctrl-Shift-F:** Autoformat selection  
**Ctrl-Enter:** Generate Report  
**Alt-PageDown / Alt-PageUp:** Open to next/previous script  

### Miscellaneous Notes
* When developing, your browser dev tools are your best friend. HoneyProxy exposes a global <code>HoneyProxy</code> object for playing around. Also look at existing Report Scripts to see what's possible.
* HoneyProxy is built with the [Dojo Toolkit](http://dojotoolkit.org/) internally. Use it as much as you can. It's great for Charting by the way. Expert Note: Some parts of dojox/* are excluded to make our release smaller. If you think they are useful, open a ticket to get them included in the next release.
* If you did something cool: Show it! If you have any issues / need help: Don't hesistate to use the GitHub Issue Tracker for this.