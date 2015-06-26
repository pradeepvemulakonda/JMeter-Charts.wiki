Welcome to the JMeter-Charts wiki!

<h4>Detailed Usage:</h4>

Before you can generate reports using this tool you need to create JMeter results file in XML format.
- To create a result file add an Aggregate Report listener.
- Set the result file type to xml as shown in the screenshot below.

Sample Perfromance test for this application in JMeter

<h6>JMeter samples</h6>
![JMeterCharts JMX](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Sample_JMeterCharts_jmx.png "JMeterCharts JMX")

<h6>Aggregate Report</h6>
![JMeterCharts Result Config](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Config_for_report.png "JMeterCharts Result Config")

<h6>Start JMeterCharts application</h6>
- start mongodb using <b>mongod</b> command
- start node application

![JMeterCharts app start](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/run_jmeter_charts.png "JMeterCharts app start")

<h6>Open browser at http://$host:$port/jc</h6>
- The host and the port can be configured in src/config.json.
- Once the changes are made the server needs to be restarted.

<h6>Sample config json</h6>
```javascript
{
	"mongoHost": "localhost", // mongodb host name
	"mongoPort": "27017", // mongodb port
	"mongoDB": "JMeterReportDB", // mongodb db name
	"httpPort": "30000" // node express port
}
```
<h5>Using JMeter Chart Application </h5>
- Once you open the application, if there are no existing projects you can create one by uploading a JMeter results file.
![JMeterCharts start page](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/initial.png "JMeterCharts start page")

- Select a JMeter results file using the browse button.
- Once the file is selected you should provide the <b>project</b>, <b>version</b> and <b>build</b> which are all mandatory.
- Once you provide the required details click <b> upload </b>

![Selected file](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Upload-before-submit.png "Selected File")

- Click <b>upload</b> and one the upload is successful the file color changes to green.

![Uploaded file](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Upload_after_submit.png "Uploaded File")

- Refreh page to load newly created project.

![Project menu](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Project_Menu.png "Project Menu")

- Select the Project "JMeterCharts" to view the versions in the menu.
- The details page on the right also shows the versions present in the project.

![Version menu](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Version_Menu.png "Version Menu")

> To View reports you need to first select the <b>config</b> tab in in the project details view and select the samples.

- Select the config tab to view the available samples for the project

![View Samples](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Set_Samples.png "View Samples")

- Select the samples to display and select <b> Set Samples </b>

![Update Samples](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Selected_Samples.png "Update Samples")

- Once the samples are set the application reloads to get the latest changes.
- Now you can select any project and see detailed charts for a specific viersion.

![View Version details](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/View_Version_Details.png "View Version Details")

- To view build details => select a specific version

![Version Menu](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Version_Menu.png "Version Menu")

- To view details of specific build click on <b>view details</b> on specific build

![Build Details](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/View_Build_Details.png "Build Details")

<h5> View and download Reports </h5>

For each version or build the application generates 3 types of charts

1. Samples vs Response time
2. Sample Response Time vs Threads
3. Active threads vs run time

<h6>Sample charts</h6>

1 Samples vs Response Time

![Sample vs response](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Sample_Response_ms.png "Sample vs response ms")

2 Samples Response ms vs No of Threads

![Sample Response ms vs No of threads](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Response_ms_vs_Threads.png "Sample Response ms vs No of Threads")

3 Active No of threads vs Run Time

![Active No of Threads vs Time](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Active%20threads.png "Active No of Threads vs Time")

<h6>Download Chart Images</h6>
- To download chart images selected the context menu on the right side of the chart and click <b>Print</b>.

![Download Chart](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Print_Menu.png "Download Chart")

- Once you click print a print preview is shown and once you click download the chart image is download to your local system.

![Print Preview](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Print_Preview.png "Print Preview")

<h6>Download Detailed PDF report for selected Verison or Build</h6>

- To download pdf report select a version/build and in the report section on the right hand side select "download Report" menu item.

![Download Report](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Download_Report.png "Download Report")

- When you select downlod report a report form is show to capture test conditions an environment.

![Report Form](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Report-Form.png "Report Form")

- When you select <b> Add Details </b>, a pdf is generted and download to your local system.

> A sample is attached for your reference [Sample Report] (https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/JMeterReport-report.pdf)
> Report generation does not work on IE, all other functionality works on IE.

<h5> Compare two version or builds </h5>

> You can compare response times between two versions or build

- Select a version which contains more than one build

![View Builds](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Multiple_Builds.png "View Builds")

- select the builds to compare and select the <b>compare</b> button.

![Compare Builds](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Compare_Builds.png "Compare Builds")

- Once you select compare a comparison chart is displayed.
> In this example the comaprison is between builds 1 and 2. Build 1 is run with 1000 concurrent users and build 2 is run with 2000 concurrent users.

![Compare Builds](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/out/docs/Comparson_chart.png "Compare Builds")

- you can downlod the chart as described above in the <b>Download charts</b> section.

<h4> Application Performance </h4>

JMeter charts performes well under load and the tests in the example are actual perfromance tets done on a local instance of the application with 1000 and 2000 concurrent users.

<h4> Additional Info </h4>

A sample jtl file is provided for your testing

[Sample Jtl file for JMeter Charts](https://github.com/pradeepvemulakonda/JMeter-Charts/blob/master/resources/JMeterCharts.jtl)








