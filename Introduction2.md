# Introduction

# Introduction

Editor was created to display tags in table. Editor allow you to change main parameters form there, observe value and set value.

&nbsp;

![Image](<lib/NewItem31.png>)

&nbsp;

&nbsp;

**Color** - &nbsp; &nbsp; &nbsp; &nbsp; Colorizing is used to easily identified tag. Color are set in ChartView as well.

**Tag Name** -&nbsp; &nbsp; Global tag name (should be unique in project). Fenix will not allow you to use two the same name in one project.

**DB** - &nbsp; &nbsp; &nbsp; &nbsp; Used only for Siemens S7/300/400 drivers. Parameter is used to set DataBlock address.

**Start** - &nbsp; &nbsp; &nbsp; &nbsp; Address from driver will start fetch data for this tag.

**Bit / Byte** -&nbsp; &nbsp; Second address for fetch data. For example if you will try get third BIT from second register \[16bit\] you will use Start-\>2 and Bit/Byte-\>3.

**Data Type** -&nbsp; &nbsp; This parameter allow you to choose data type. After when driver fill get data from device will convert it into this data type.

**Memory Area** -&nbsp; &nbsp; Parameter to inform driver which part of memory should be fetch.

**Bytes Order** -&nbsp; &nbsp; Parameter is used to inform driver how order fetched data before converting into selected data type.

**Value** - &nbsp; &nbsp; Field is used to show actual value.

**Progress** - &nbsp; &nbsp; Filed contain progress bar which indicate status of the driver

**Set Value** -&nbsp; &nbsp; &nbsp; Used to set data in remote deice

**Description** -&nbsp; &nbsp; Filed contain description data provided by user.

***
_Created with the Personal Edition of HelpNDoc: [What is a Help Authoring tool?](<https://www.helpauthoringsoftware.com/articles/what-is-a-help-authoring-tool/>)_
