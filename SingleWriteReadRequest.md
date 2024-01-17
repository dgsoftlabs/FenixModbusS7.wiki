# Single Write / Read Request

# Single Read / Write Request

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


***
_Created with the Personal Edition of HelpNDoc: [What is a Help Authoring tool?](<https://www.helpauthoringsoftware.com>)_
