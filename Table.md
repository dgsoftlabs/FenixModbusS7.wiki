# Table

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

&nbsp;


***
_Created with the Personal Edition of HelpNDoc: [Easily Add Encryption and Password Protection to Your PDFs](<https://www.helpndoc.com/step-by-step-guides/how-to-generate-an-encrypted-password-protected-pdf-document/>)_
