# C# Logging Script

# C# Logging Script

&nbsp;

At the&nbsp; begging you must check, which triggers are installed in system. Follow the procedure below. You have possibility to define your own timer.

&nbsp;

![Image](<lib/m\_CTimers.png>)

Next step is bind you timer to script file. Timer will invoke Cycle() method according to defined time. Method Start() and Stop() are not related with the timer.Follow on the procedure below:

&nbsp;

![Image](<lib/m\_CTimerSelect.png>)

&nbsp;

If&nbsp; you selected right Timer, you can define logging script.To temporary blocking script you can use option **\[Enable : false\]** in **\*Properties\***. To open script file follow procedure below:

&nbsp;

&nbsp;

&nbsp;

![Image](<lib/m\_CEditScriot.png>)

&nbsp;

using System;

using ProjectDataLib;

using System.Windows.Forms;

using System.Collections.Generic;

using System.Linq;

using System.IO;

&nbsp;

public class Script : ScriptModel

{

&nbsp;&nbsp; &nbsp; &nbsp; StreamWriter file; &nbsp; &nbsp;

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; //Invoke one time during driver start

&nbsp; &nbsp; public override void Start()

&nbsp; &nbsp; {

&nbsp; &nbsp; &nbsp; &nbsp; //Open stream

&nbsp; &nbsp; &nbsp; &nbsp; file = new StreamWriter("C://logg.csv");

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //Output Windows

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; Write("Logg Started: " + DateTime.Now.ToString());

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; //Create Header

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; file.WriteLine(@"Date ; Tag10 ; Tag11");

&nbsp; &nbsp; }

&nbsp;

&nbsp; &nbsp; //Invoke cyclicaly (timer setup)

&nbsp; &nbsp; public override void Cycle()

&nbsp; &nbsp; {

&nbsp; &nbsp; &nbsp; &nbsp; //Output Window

&nbsp; &nbsp; &nbsp; &nbsp; Write("Cycle Record: " + DateTime.Now.ToString());

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; //Save data to file

&nbsp; &nbsp; &nbsp; &nbsp; file.WriteLine(DateTime.Now.ToString()+";"+GetTag("Tag10")+";"+GetTag("Tag11"));

&nbsp; &nbsp; }

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; //Invoke one time during driver stop

&nbsp; &nbsp; public override void Stop()

&nbsp; &nbsp; {

&nbsp; &nbsp; &nbsp; &nbsp; //Output Windows

&nbsp;&nbsp; &nbsp; &nbsp; Write("Logg Stopped: " + DateTime.Now.ToString());

&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; //Save and Close stream

&nbsp;&nbsp; &nbsp; &nbsp; file.Close();

&nbsp;&nbsp; &nbsp; &nbsp; file = null;

&nbsp; &nbsp; }

}

&nbsp;

This script will be logging all Tags int to **C://logg.csv.** Script will start when you start any editor (TableView, ChartView).

&nbsp;

![Image](<lib/m\_ScriptViz.png>)

&nbsp;

Model script has implemented Write Method. This method is created due to communicate script with the user. All information you can watch in **\*Output\*** window.

***
_Created with the Personal Edition of HelpNDoc: [Converting Word Docs to eBooks Made Easy with HelpNDoc](<https://www.helpndoc.com/step-by-step-guides/how-to-convert-a-word-docx-file-to-an-epub-or-kindle-ebook/>)_
