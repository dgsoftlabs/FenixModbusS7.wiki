# Fenix Modbus

## Open Fenix Manager

There are several ways to start the program. The first method is to find a shortcut on the desktop. Shortcut indicates actual version of the program Fenix. Application will start after the double-click on the shortcut . Shortcuts looks like picture below

![Image](<lib/NewItem36.png>)

The next way is find shortcut on Menu Start and double click on it then application will start. Picture below represent apparent in 

### Menu Start.

![Image](<lib/NewItem37.png>)

Other way is go directly to installation location on hard drive and double click on the Fenix.exe Windows 7, 8, 8.1, 10**

***\<System Hard Drive\>\\Program Files (x86)\\D.G\\Fenix.exe***

After start of the application, you will see window shown below. On start Fenix will check updates on server. If your application won't be actual

Fenix will tell you about it. If there are any updates on Status Strip you will see label Completed. There is a possibility check updates manually, you must click to Help-\>Check For Updates. To download you must go to Website: **http://sourceforge.net/projects/fenixmodbus/.**

![Image](<lib/NewItem38.png>)

Window below represent manual updates checking.

![Image](<lib/NewItem39.png>)

###Add New Project

Click **New**, you will see window below. Fill all fields. Fields with **[*]** are required. If you want to use HttpServer,you need to leave c option **[Http Template -> Add files]** checked,then click save.

![Image](<lib/m\_AddProject.png>)

Fenix will ask you to give path location for project. Fenix will create appropriate files structure (if you selected \<Add Files\> option). Software has representation of this structure in **\[Solution Explorer\] **

![Image](<lib/NewItem40.png>)


If you just created project,and you want to change any parameters, you can easily change them using 

**\[Properties\]**&nbsp;

![Image](<lib/m\_ProjectProp.png>)


## Add Connection

Before you start you must check drivers are installed in your system. Click **\[Tools -\> Driver Configuration\] and** you will see the window below:

You will find there information about&nbsp; already installed drivers in the system. Name, Version, Path. You can use this window to mange your drivers. Button reset is used&nbsp;

to force Fenix to&nbsp; search for driver in path location during startup and rewrite configuration file for driver. Fenix use file&nbsp; \***GlobalConfiguration.xml\*** for&nbsp;

loading driver to memory located in installation folder.

![Image](<lib/NewItem32.png>)

If required driver is installed in the system you can add new connection to system. Select **\<Project01\>** from **\*Solution Explorer\*,** click the right mouse button and select **\[Add Connection\]. Then** fill all fields and parameters and click save

![Image](<lib/m\_AddConnection.png>)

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




# Tags Visibility

## Tags Show / Hide

Parameter below give you possibility to show or hide tag in TableView



![Image](<lib/NewItem14.png>)



# Start Communcation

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


# Start Fetching Data

1. Select node to show observation&nbsp; level
2. Choose appropriate editor. Editor should open
3. Start / Stop Communication (selected node)
4. Start / Stop Communication (all drivers)
5. TableView
6. ChartView

![Image](<lib/NewItem41.png>)

# Use VBScript script for InternalTag

Before you start to create script, you must add timer, which will be invoke script to certain period cyclically **\[02 Time \[ms\]\].** To add timer double click to **\<Internal Tags\>** node and go to **\*Properties\***&nbsp; and follow picture below:



![Image](<lib/m\_AddTimerToScript.png>)



Add script **(GetTag("Temp1") +GetTag("Temp2")+GetTag("Temp3")+GetTag("Temp4")+GetTag("Temp5")) / 5** you must double click to node **\<Average\>** and go to **\*Properties\*** and follow picture below:



![Image](<lib/m\_AddIntTagScript.png>)


# Tag Value Display Formatting

# Usage

&nbsp;

Fenix allow you to format display value in different ways. You can use formating string to control display.

&nbsp;

![Image](<lib/NewItem13.png>)

&nbsp;

# Standard Numeric Format Strings

&nbsp;

Standard numeric format strings are used to format common numeric types. A standard numeric format string takes the form Axx, where:

&nbsp;

* A is a single alphabetic character called the format specifier. Any numeric format string that contains more than one alphabetic character, including white space, is interpreted as a custom numeric format string.
* xx is an optional integer called the precision specifier. The precision specifier ranges from 0 to 99 and affects the number of digits in the result. Note that the precision specifier controls the number of digits in the string representation of a number. It does not round the number itself.

&nbsp;

Example:&nbsp; &nbsp; Format Value - \> {0:X2}

&nbsp;

| **"C" or "c" Currency** 123.456 ("C", en-US) -\> $123.46 123.456 ("C", fr-FR) -\> 123,46 € 123.456 ("C", ja-JP) -\> ¥123 -123.456 ("C3", en-US) -\> ($123.456) -123.456 ("C3", fr-FR) -\> -123,456 € -123.456 ("C3", ja-JP) -\> -¥123.456 | **"D" or "d" Decimal** 1234 ("D") -\> 1234 -1234 ("D6") -\> -001234 | **"E" or "e" Exponential (scientific)** 1052.0329112756 ("E", en-US) -\> 1.052033E+003 1052.0329112756 ("e", fr-FR) -\> 1,052033e+003 -1052.0329112756 ("e2", en-US) -\> -1.05e+003 -1052.0329112756 ("E2", fr\_FR) -\> -1,05E+003 | **"F" or "f" Fixed-point** 1234.567 ("F", en-US) -\> 1234.57 1234.567 ("F", de-DE) -\> 1234,57 1234 ("F1", en-US) -\> 1234.0 1234 ("F1", de-DE) -\> 1234,0 -1234.56 ("F4", en-US) -\> -1234.5600 -1234.56 ("F4", de-DE) -\> -1234,5600 |
| --- | --- | --- | --- |
| **"G" or "g" General** -123.456 ("G", en-US) -\> -123.456 -123.456 ("G", sv-SE) -\> -123,456 123.4546 ("G4", en-US) -\> 123.5 123.4546 ("G4", sv-SE) -\> 123,5 -1.234567890e-25 ("G", en-US) -\> -1.23456789E-25 -1.234567890e-25 ("G", sv-SE) -\> -1,23456789E-25 | **"X" or "x" Hexadecimal** 255 ("X") -\> FF -1 ("x") -\> ff 255 ("x4") -\> 00ff -1 ("X4") -\> 00FF | **"R" or "r" Round-trip** 123456789.12345678 ("R") -\> 123456789.12345678 -1234567890.12345678 ("R") -\> -1234567890.1234567 | **"P" or "p" Percent** 1 ("P", en-US) -\> 100.00 % 1 ("P", fr-FR) -\> 100,00 % -0.39678 ("P1", en-US) -\> -39.7 % -0.39678 ("P1", fr-FR) -\> -39,7 % |
| **"N" or "n" Number** 1234.567 ("N", en-US) -\> 1,234.57 1234.567 ("N", ru-RU) -\> 1 234,57 1234 ("N1", en-US) -\> 1,234.0 1234 ("N1", ru-RU) -\> 1 234,0 -1234.56 ("N3", en-US) -\> -1,234.560 -1234.56 ("N3", ru-RU) -\> -1 234,560 | &nbsp; | &nbsp; | &nbsp; |


&nbsp;

&nbsp;

# Custom Numeric Format Strings

&nbsp;

You can create a custom numeric format string, which consists of one or more custom numeric specifiers, to define how to format numeric data. A custom numeric format string is any format string that is not a standard numeric format string.

&nbsp;

Example:&nbsp; &nbsp; Format Value - \> {0:00.00}, {0:(###) ###-####}, {0:\[##-##-##\]}, {"Value: {0}"}

&nbsp;

| **"0" Zero placeholder** Replaces the zero with the corresponding digit if one is present; otherwise, zero appears in the result string. 1234.5678 ("00000") -\> 01235 0.45678 ("0.00", en-US) -\> 0.46 0.45678 ("0.00", fr-FR) -\> 0,46 | **"#" Digit placeholder** Replaces the "#" symbol with the corresponding digit if one is present; otherwise, no digit appears in the result string.&nbsp; Note that no digit appears in the result string if the corresponding digit in the input string is a non-significant 0. For example, 0003 ("####") -\> 3. 1234.5678 ("#####") -\> 1235 0.45678 ("#.##", en-US) -\> .46 0.45678 ("#.##", fr-FR) -\> ,46 | **"." Decimal point** Determines the location of the decimal separator in the result string. 0.45678 ("0.00", en-US) -\> 0.46 0.45678 ("0.00", fr-FR) -\> 0,46 |  **"," Group separator and number scaling** Serves as both a group separator and a number scaling specifier. As a group separator, it inserts a localized group separator character between each group. As a number scaling specifier, it divides a number by 1000 for each comma specified. 2147483647 ("##,#", en-US) -\> 2,147,483,647 2147483647 ("##,#", es-ES) -\> 2.147.483.647 Scaling specifier: 2147483647 ("#,#,,", en-US) -\> 2,147 2147483647 ("#,#,,", es-ES) -\> 2.147 |
| --- | --- | --- | --- |
| **"%" Percentage placeholder** Multiplies a number by 100 and inserts a localized percentage symbol in the result string. 0.3697 ("%#0.00", en-US) -\> %36.97 0.3697 ("%#0.00", el-GR) -\> %36,97 0.3697 ("##.0 %", en-US) -\> 37.0 % 0.3697 ("##.0 %", el-GR) -\> 37,0 % | **"‰" Per mille placeholder** Multiplies a number by 1000 and inserts a localized per mille symbol in the result string. 0.03697 ("#0.00‰", en-US) -\> 36.97‰ 0.03697 ("#0.00‰", ru-RU) -\> 36,97‰ |  **"E0" "E+0" "E-0" "e0" "e+0" "e-0" Exponential notation** If followed by at least one 0 (zero), formats the result using exponential notation. The case of "E" or "e" indicates the case of the exponent symbol in the result string. The number of zeros following the "E" or "e" character determines the minimum number of digits in the exponent. A plus sign (+) indicates that a sign character always precedes the exponent. A minus sign (-) indicates that a sign character precedes only negative exponents. 987654 ("#0.0e0") -\> 98.8e4 1503.92311 ("0.0##e+00") -\> 1.504e+03 1.8901385E-16 ("0.0e+00") -\> 1.9e-16&nbsp; | **\\ Escape character** Causes the next character to be interpreted as a literal rather than as a custom format specifier. 987654 ("\\###00\\#") -\> #987654# |
|  **'string' "string"** Literal string delimiter Indicates that the enclosed characters should be copied to the result string unchanged. 68 ("# ' degrees'") -\> 68 degrees 68 ("#' degrees'") -\> 68 degrees |  **; Section separator** Defines sections with separate format strings for positive, negative, and zero numbers. 12.345 ("#0.0#;(#0.0#);-\\0-") -\> 12.35 0 ("#0.0#;(#0.0#);-\\0-") -\> -0- -12.345 ("#0.0#;(#0.0#);-\\0-") -\> (12.35) 12.345 ("#0.0#;(#0.0#)") -\> 12.35 0 ("#0.0#;(#0.0#)") -\> 0.0 -12.345 ("#0.0#;(#0.0#)") -\> (12.35) |  **Other** All other characters The character is copied to the result string unchanged. 68 ("# °") -\> 68 ° | &nbsp; |


&nbsp;

# ASCII

### Method1

Using formating string {0:ASCII} its working with all types.

&nbsp;

![Image](<lib/NewItem30.png>)

&nbsp;

![Image](<lib/NewItem29.png>)

&nbsp;

### Method2

This setting show you how you can get ASCII code from remote device using formating and VBScript.

&nbsp;

**Internal Tags**

&nbsp;

![Image](<lib/NewItem1.png>)![Image](<lib/NewItem2.png>)

&nbsp;

**Tags Settings**

![Image](<lib/NewItem10.png>)![Image](<lib/NewItem11.png>)

**Display Data**

### ![Image](<lib/NewItem12.png>)

# Configuration Example

![Image](<lib/NewItem8.png>)

![Image](<lib/NewItem7.png>)

