---
title: Visual Studio Debugger
permalink: /Visual Studio Debugger/
---

The Visual Studio has a built in debugger that will attach to a server of your choice (login, char, map). Using this debugger can help resolve situations where a server is crashing with little information provided.

Getting Visual Studio Debugger
==============================

The Visual Studio Debugger is provided with all installs of Microsoft Visual Studio.

Using VS Debugger with rAthena
==============================

Start rAthena with VS Debugger
------------------------------
When you can reproduce a crash, it's often useful to directly start rAthena from VS Debugger.
In this example we'll start the map-server in debug mode by making sure the option on the main navigation bar is set to Debug from the rAthena solution file. Compile your rAthena solution. Once it's done right click the server that is crashing (login, char, map) from the Solution Explorer and select Debug > Start Instance.

The instance will start and at this point we can reproduce the crash. When a window comes up asking if you want to break or continue, click continue once and then break when the second window pops up. This should now take you to the location of the crash point.

Sometimes these locations are C/C++ libraries, so make sure you navigate to the last rAthena function called. This can easily be done by looking at the bottom of your display and following the [Call Stack](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-use-the-call-stack-window). Double clicking on each entry will take you to the location.

If you feel that is a development problem, feel free to submit a bug with that full report and one of the core developers can look into it.

See Also
--------

-   [Learn to debug using the Visual Studio Debugger](https://docs.microsoft.com/en-us/visualstudio/debugger/getting-started-with-the-debugger)

[Category:Debugging](/Category:Debugging "wikilink")