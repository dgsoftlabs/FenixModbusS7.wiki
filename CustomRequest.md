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

&nbsp;


***
_Created with the Personal Edition of HelpNDoc: [Enhance Your Documentation with HelpNDoc's Advanced Project Analyzer](<https://www.helpndoc.com/feature-tour/advanced-project-analyzer/>)_
