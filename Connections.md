# Connections

# Connections

&nbsp;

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

***
_Created with the Personal Edition of HelpNDoc: [Keep Your Sensitive PDFs Safe with These Easy Security Measures](<https://www.helpndoc.com/step-by-step-guides/how-to-generate-an-encrypted-password-protected-pdf-document/>)_
