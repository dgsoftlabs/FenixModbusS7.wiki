# Events

# Events

&nbsp;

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

***
_Created with the Personal Edition of HelpNDoc: [Full-featured Kindle eBooks generator](<https://www.helpndoc.com/feature-tour/create-ebooks-for-amazon-kindle>)_
