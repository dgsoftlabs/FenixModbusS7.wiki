# Tags

# Tags

&nbsp;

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

***
_Created with the Personal Edition of HelpNDoc: [Ensure High-Quality Documentation with HelpNDoc's Hyperlink and Library Item Reports](<https://www.helpndoc.com/feature-tour/advanced-project-analyzer/>)_
