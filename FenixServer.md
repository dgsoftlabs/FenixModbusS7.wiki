# Fenix Server

### Open Fenix Server

There are several ways to start the program. The first method is to find a shortcut on the desktop. Shortcut indicates

actual version of the program **\*Fenix \***. Double-click on the shortcut then the application will start. Shortcuts looks like picture below

FENIX SERVER IS USED ONLY FOR PROJECT **READ ONLY** AND TEMPORARY CHANGES\!\!\! ALL CHANGES MUST BE DONE IN FENIX MANAGER\!\!\!

![Image](<lib/NewItem36.png>)


The next way is find shortcut on Menu Start and double click on it then application will start. Picture below represent apparent in **\[Menu Start\]**.

![Image](<lib/NewItem37.png>)


Other way is go directly to installation location on hard drive and double click on the **FenixServer.exe**


**Windows 7, 8, 8.1, 10**

\<System Hard Drive\>\\Program Files (x86)\\D.G\\FenixServer.exe


When you start application you should see window below:


![Image](<lib/s\_MainWindow.png>)


### &#50;. Open Project

Choose **\[Open\]** from menu and select creted in Fenix Manger file **\*.psf** when you finshed project will be load to window

![Image](<lib/s\_LoadedProject.png>)

## File Hierarchy

Structure below is created during project creating.

![Image](<lib/NewItem45.png>)

**auth.html** - Server will show this page when user will not have authorization

**favicon.ico** - Icon displayed by WebBrowser near to URL.

**fenixlib.js** - Code related with data request

**index.html** - Main page with all content

**jquery-2.2.0** - JQuery library

**flot-0.8.3 -** Flot library (Chart functionality)

**jquery-ui-1.11.4 -** JQuery user interface library

**script.js** - Place where you can create script and place for PageUI script.

### Start Communication

Before you start you must check few parameters. Firstly you must choose with access you prefer (with password or not password) **\[02 Authentication\]**. We will use **\[Basic\]** with password.

We must add user ant their password for access to do this follow procedure below:

![Image](<lib/s\_AddUser.png>)

Everything you can do from Fenix Manager.


Window **\*Connections\*** show all connection:

&#49;. \[**Fenix Server\]** Connection between Server and WebBrowser

&#50;. **\[pl001\]** Connection between Server and Remote Modbus Device

![Image](<lib/s\_startComm.png>)

To start communication click to button start:

![Image](<lib/s\_BtStart.png>)

Communication started, go to WebBroser in URL write **http://127.0.0.1** or **http://localhost** typed password and you should see screen below:

![Image](<lib/s\_Webbrowser.png>)

# Autorun

Fenix have possibility to run and load project during windows start-up. To do this you must select option from **Project-\>Autostart**

![Image](<lib/NewItem42.png>)

Fenix will add Task to windows scheduler.

![Image](<lib/NewItem44.png>)


During start windows Fenix will start and will load last project. Project path is stored in registry **HKEY\_CURRENT\_USER\\Software\\Fenix\\LastPath.**

Path is updated every time when user open project by Fenix Server or Fenix Manager.


# Connections

**Request**

&nbsp;

//REFRESH CONNECTIONS

$(document).ready(function ConnectionsReadPoll(){ &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; $.ajax({

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; method: "POST",

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; url: "Connections/All/All",

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; data: Connections

&nbsp; &nbsp; &nbsp; &nbsp; })

&nbsp; &nbsp; &nbsp; &nbsp; .done(function( msg ) {

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Get JSON Data

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var obj1 = jQuery.parseJSON(msg);

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Connections = obj1;

&nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; setTimeout(ConnectionsReadPoll,2000);

});

&nbsp;

**Response**

\[{"driverParam":{"Ip":"127.0.0.1","Port":502,"Timeout":1000,"ReplyTime":1500},"connectionName":"pl001","DriverName":"ModbusMasterTCP","isLive":true}\]

&nbsp;

&nbsp;

**Example (JQuery / JavaScript usage):**

&nbsp;

Connections\["pl001"\].connectionName

Connections\["pl001"\].DriverName

Connections\["pl001"\].isLive

Connections\["pl001"\].driverParam.Ip

Connections\["pl001"\].driverParam.Port

Connections\["pl001"\].driverParam.Timeout

Connections\["pl001"\].driverParam.ReplyTime


# Graph

Functionality is responsible to pool data from server for Graph. Function is invoke cyclically every 2000 ms. Fenix use FLOT library.Max. 10 lasts point can be displayed on Web Graph


### Request

```js
$(document).ready(function pollGraph(){

    var data = {};

    $.ajax({
        method: "POST",
        url: "Graph/All/All",
        data: null
    })
    .done(function( msg ) {
        data = jQuery.parseJSON(msg);

        $.plot("#ChartHolder", data, {
            xaxis: {
                mode: "time"
            }
        });
    });

    setTimeout(pollGraph, 2000);

});
```


### Response Server Response:

```js

\[{"label":"Tag0","data":\[\[1442354471942,0.0\],\[1442354473518,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag1","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag2","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag3","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag4","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag5","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag6","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag7","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag8","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]},{"label":"Tag9","data":\[\[1442354471942,0.0\],\[1442354473533,0.0\],\[1442354475094,0.0\],\[1442354476654,0.0\],\[1442354478214,0.0\],\[1442354479774,0.0\],\[1442354481334,0.0\],\[1442354482894,0.0\],\[1442354484454,0.0\],\[1442354486014,0.0\]\]}\]
```
# Events


The code below is using to fetch data form Fenix Server relented with Events.

&nbsp;

**Server Request:**

&nbsp;

//REFRESH EVENTS

$(document).ready(function EventsReadPoll(){ &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; $.ajax({

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; method: "POST",

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; url: "Events/All/All",

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; data: Events

&nbsp; &nbsp; &nbsp; &nbsp; })

&nbsp; &nbsp; &nbsp; &nbsp; .done(function( msg ) {

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Get JSON Data

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Events = jQuery.parseJSON(msg);

&nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; setTimeout(EventsReadPoll,2000);

});

&nbsp;

**Server Response:**

&nbsp;

\[{"Tm":"2015-09-04T22:27:53.1200686+02:00","Mess":"Warning: Device not respond. COILS.READ.- Timeout","frDateTime":"2015-09-04 22:27"},

{"Tm":"2015-09-04T22:27:54.6331551+02:00","Mess":"Error: ModbusMasterRTU.bWorker\_DoWork :Unable to write data to the transport connection:","frDateTime":"2015-09-04 22:27"},

{"Tm":"2015-09-04T22:27:56.3812551+02:00","Mess":"Error:ModbusMasterTCP.bWorker\_RunWorkerCompleted :The operation is not allowed on non-connected sockets.","frDateTime":"2015-09-04 22:27"}\]

&nbsp;

**Example (JavaScript Usage):**

&nbsp;

$.each(Events, function (indx, obj) {

&nbsp; &nbsp; $('div').append(indx + " " + obj.Tm + " " + obj.Mess + " " + obj.frDataTime);

});

&nbsp;

&nbsp;

**Reset Alarms from Html/ JavaScript**

&nbsp;

//Button Events

&nbsp; &nbsp; $(function(){

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; $('#btClrAlarms').on('click',function(){

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $.ajax({

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; method: "POST",

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; url: "Server/Alarms/Clr/\*",

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; data: {reguest: "empty"}

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; })

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .done(function( msg ) {

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; alert(msg);

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; });


# Single Write / Read Request

### Logic Behind

Fenix use logic behind created in JQuery to get/send data from/to server. This chapter described single request (one request for single object). Code1 is invoked during first page loading and is responsible to find all \<input class="Tag" id="???"\> and make relation with "Tag". This code attach event handler for ENTER button. Simply is used for writing tag value. Code2 is responsible for reading objects and is invoked cyclically. Time depend on value type in function setTimeout&nbsp; in \[ms\].

&nbsp;

&nbsp;

**Code1**

//ATTACHED EVENT

function attachEventy(){&nbsp;

&nbsp;

&nbsp; &nbsp; $(".Tag").on("keypress",function(e){&nbsp;

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //Enter button

&nbsp; &nbsp; &nbsp; &nbsp; if (e.which == 13) {

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Connect to field -\> Tag/TagName/Param/Value : Optional

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var req = "Tag/" + $(e.target).attr("id") + "/Value/" + $(e.target).val();

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Feedback from server

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $.post(req,function(data){

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; alert("DATA CHANGED \!");

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return false; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; }&nbsp; &nbsp;

&nbsp; &nbsp; }); &nbsp; &nbsp;

};

&nbsp;

**Code2**

&nbsp;

//SEARCHING FOR / TIMER / USER / MACHINE / TAG

$(document).ready(function allReadPoll(){

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; //Every timers handling

&nbsp; &nbsp; $('div.Timer, div.User, div.Tag, div.Machine').each(function( index ) {

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //request

&nbsp; &nbsp; &nbsp; &nbsp; var req = $(this).attr('class')+"/" + $(this).attr('id') + "/Value";

&nbsp; &nbsp; &nbsp; &nbsp; var id = $(this).attr('id');

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //request to server

&nbsp; &nbsp; &nbsp; &nbsp; $.post(req,function(data){

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //server response

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $('div#'+id).html(data);

&nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; setTimeout(allReadPoll,1000);

});

&nbsp;

### HTML

&nbsp;

**Write&nbsp; Tag**

In HTML you are able to create code which will be responsible to write Tag value. To do this you must use following code in HTML:

\<input type="text" class="Tag" id="Tag0" / \>. "Tag0" this the tag name in Fenix and must be unique. In HTML will appear input element and when you write data and push enter data will be send to server.

This functionality is usable only for Tag object.

&nbsp;

&nbsp;

**Read Tag / Timer / User / Machine**

Reading functionality is usable for following elements:&nbsp;

&nbsp;

Tag &nbsp; &nbsp; &nbsp; &nbsp; - Basic communication element from Fenix &nbsp; &nbsp; &nbsp; &nbsp; \<div class="Tag" id="Tag0"\>\</div\>

Timer&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Actual Fenix Server time &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<div class="Timer"\>\</div\>

User &nbsp; &nbsp; &nbsp; &nbsp; - Current logged user in Fenix Server&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<div class="User"\>\</div\>

Machine &nbsp; &nbsp; - Machine name where the Fenix Server is installed&nbsp; &nbsp; \<div class="Machine"\>\</div\>



# Tags

Inside **fenixlib.js** was implemented mechanism for refreshing Tags objects.

&nbsp;

**Request**

&nbsp;

//REFRESH TAGS

$(document).ready(function TagsReadPoll(){ &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; $.ajax({

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; method: "POST",

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; url: "Tags/All/All",

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; data: {reguest: "empty"}

&nbsp; &nbsp; &nbsp; &nbsp; })

&nbsp; &nbsp; &nbsp; &nbsp; .done(function( msg ) {

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Get JSON Data

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var obj1 = jQuery.parseJSON(msg);

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //JSON table element iteration

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Tags = {};

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $.each(obj1, function(idx, obj) {

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //element prop. connection to "TAGS"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Tags\[obj.tagName\] = obj

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; setTimeout(TagsReadPoll,2000);

});

&nbsp;

**JSON Response form Fenix Server**

\[{"tagName":"Tag0","areaData":"Coils","startData":0,"deviceAdress":1,"scAdres":0,"value":true,"formattedValue":"True","typeData":"BIT","description":""},{"tagName":"Tag1","areaData":"Coils","startData":1,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag2","areaData":"Coils","startData":2,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag3","areaData":"Coils","startData":3,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag4","areaData":"Coils","startData":4,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag5","areaData":"Coils","startData":5,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag6","areaData":"Coils","startData":6,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag7","areaData":"Coils","startData":7,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag8","areaData":"Coils","startData":8,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag9","areaData":"Coils","startData":9,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""}\]

&nbsp;

**Example (JavaScript Usage):**

&nbsp;

Tags\["Tag0"\].tagName

Tags\["Tag0"\].areaData

Tags\["Tag0"\].startData

Tags\["Tag0"\].deviceAdress

Tags\["Tag0"\].scAdres

Tags\["Tag0"\].value

Tags\["Tag0"\].formattedValue

Tags\["Tag0"\].typeData

Tags\["Tag0"\].description




# Table

Functionality is responsible to pool data from server for Table. Function is invoke cyclically every 1000 ms.

&nbsp;

//SEARCHNING FOR TABLE

$(document).ready(function pollTable(){

&nbsp;

&nbsp; &nbsp; $('div.Table').each(function(index,obj){

&nbsp;&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //Wait to refresh Tags

&nbsp; &nbsp; &nbsp; &nbsp; if ($.isEmptyObject(Tags))

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //all inputs

&nbsp; &nbsp; &nbsp; &nbsp; var inputs = {};&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //logic for detect tags changes&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; var TagsNamesAct="";

&nbsp; &nbsp; &nbsp; &nbsp; $.each(Tags,function(names){

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; TagsNamesAct = TagsNamesAct + names;

&nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //Change Configuration

&nbsp; &nbsp; &nbsp; &nbsp; if(TagsNamesAct \!= TagsNamesPrev \|\| $('td input').length == 0)

&nbsp; &nbsp; &nbsp; &nbsp; {

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //clean div

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $(obj).html("");

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //create new inputs of not exist

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $.each(Tags,function(indx, obj){

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; inputs\[indx\] = "\<input type='text' class='Tag' id='"+indx+"'/\>";

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Add Table

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $(obj).append("\<table\>\<thead\>\</thead\>\<tbody\>\</tbody\>\</table\>");

&nbsp;&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Go trought Tags

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var table = $(obj).children('table');

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var thead = table.children('thead');

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Add Th

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; thead.append('\<th\> Name &nbsp; &nbsp; &nbsp; &nbsp; \</th\>')

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append('\<th\> Device Adress\</th\>')

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append('\<th\> Start&nbsp; &nbsp; &nbsp; &nbsp; \</th\>')

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append('\<th\> Bit/Byte &nbsp; &nbsp; \</th\>')

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append('\<th\> Data Type&nbsp; &nbsp; \</th\>')

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append('\<th\> Area Data&nbsp; &nbsp; \</th\>')

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append('\<th\> Value&nbsp; &nbsp; &nbsp; &nbsp; \</th\>')

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append('\<th\> Description&nbsp; \</th\>')

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append('\<th\> Set Value&nbsp; &nbsp; \</th\>');

&nbsp;&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Tags iternation

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var tbody = table.children('tbody');

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $.each(Tags,function(indx, obj){

&nbsp;&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //add row before

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; tbody.append("\<tr\>\</tr\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var td = tbody.children("tr:last-child");

&nbsp;&nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //add columens

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; td.append("\<td\>" +indx+ &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; "\</td\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append("\<td\>" +obj.deviceAdress+ &nbsp; "\</td\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append("\<td\>" +obj.startData+&nbsp; &nbsp; &nbsp; "\</td\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append("\<td\>" +obj.scAdres+&nbsp; &nbsp; &nbsp; &nbsp; "\</td\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append("\<td\>" +obj.typeData+ &nbsp; &nbsp; &nbsp; "\</td\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append("\<td\>" +obj.areaData+ &nbsp; &nbsp; &nbsp; "\</td\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append("\<td\>" +obj.formattedValue+ "\</td\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append("\<td\>" +obj.description+&nbsp; &nbsp; "\</td\>")

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; .append("\<td\>" +inputs\[indx\]+ &nbsp; &nbsp; &nbsp; "\</td\>");

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; });

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //searching for "undefined"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $(trs).children('td:contains(undefined)').text("n/a");

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //attach Events

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; attachEventy();

&nbsp; &nbsp; &nbsp; &nbsp; }

&nbsp; &nbsp; &nbsp; &nbsp; else

&nbsp; &nbsp; &nbsp; &nbsp; {

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //Get Table

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var table = $(obj).children('table');

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var tbody = table.children('tbody');

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var trs = tbody.children('tr');

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var tds = trs.children('td');

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //pobranie tylko ts

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var sel = tds.not(':has(input)');

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //iteration

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var jump=0;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $.each(Tags,function(ine,obb){

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sel.eq(jump).html(String(Tags\[ine\].tagName));

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sel.eq(jump+1).html(String(Tags\[ine\].deviceAdress));

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sel.eq(jump+2).html(String(Tags\[ine\].startData));

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sel.eq(jump+3).html(String(Tags\[ine\].scAdres));

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sel.eq(jump+4).html(String(Tags\[ine\].typeData));

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sel.eq(jump+5).html(String(Tags\[ine\].areaData));

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sel.eq(jump+6).html(String(Tags\[ine\].formattedValue));

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sel.eq(jump+7).html(String(Tags\[ine\].description));

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; jump = jump + 8;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; })

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; //searching for "undefined"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $(trs).children('td:contains(undefined)').text("n/a");

&nbsp; &nbsp; &nbsp; &nbsp; }

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //refresh name

&nbsp; &nbsp; &nbsp; &nbsp; TagsNamesPrev = TagsNamesAct;

&nbsp; &nbsp; });

&nbsp; &nbsp; setTimeout(pollTable,1000);

});

&nbsp;

**Server Response:**

\[{"tagName":"Tag0","areaData":"Coils","startData":0,"deviceAdress":1,"scAdres":0,"value":true,"formattedValue":"True","typeData":"BIT","description":""},{"tagName":"Tag1","areaData":"Coils","startData":1,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag2","areaData":"Coils","startData":2,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag3","areaData":"Coils","startData":3,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag4","areaData":"Coils","startData":4,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag5","areaData":"Coils","startData":5,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag6","areaData":"Coils","startData":6,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag7","areaData":"Coils","startData":7,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag8","areaData":"Coils","startData":8,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""},{"tagName":"Tag9","areaData":"Coils","startData":9,"deviceAdress":1,"scAdres":0,"value":false,"formattedValue":"False","typeData":"BIT","description":""}\]


# Custom Request

# Custom solution

If the proposition from fenix is not appropriate for you you can crate your own solution based on few simple request shown below.

### Read

\[Object\] / \[Object Name\] / \[Field\]

&nbsp;

Example:

Tag/Tag0/Value

&nbsp;

//Read request to Fenix Server

$.post("Tag/Tag0/Value", function (response) {

&nbsp; &nbsp; //Response contain data from Fenix Server&nbsp;

&nbsp; &nbsp; Alert(response);

});

### Write

\[Object\] / \[Object Name\] / \[Field\] / \[Value\]

&nbsp;

Example:

Tag/Tag0/Value/20

&nbsp;

//Write request to Fenix Server

$.post("Tag/Tag0/Value/20", function (response) {

&nbsp; &nbsp; //Response contain data from Fenix Server

});

&nbsp;

**Allowed operation**

Timer {read}

Machine {read}

User {read}

Tag {read , write}
