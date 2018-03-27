# Windows Ribbon Tutorial

This tutorial will show you how to create a Ribbon application similar to WordPad. You will learn how to design the ribbon using the Ribbon Designer and how to hook it up to your application.

Before you start the tutorial, you may want to browse through the [MSDN documentation for the Windows Ribbon Framework](http://msdn.microsoft.com/en-us/library/dd371191(v=VS.85).aspx). This will give you some insights into the philosophy behind this framework. You can skip over the parts the discuss the XML format and the C++ APIs. These details will be handled by the Ribbon Designer and the Delphi Ribbon Class Library respectively.

You should have downloaded and unpacked the "[Windows Ribbon Framework for Delphi](http://bilsen.com/windowsribbon/index.shtml)". The library contains the following directories:

  * **Designer:** this directory contains the source code for Ribbon Designer.
  * **Designer\Bin:** this directory contains the pre-compiled version of the Ribbon Designer. Just start RibbonDesigner.exe to launch it. Also a PowerShell Script is included which converts an XML file saved by the Ribbon Designer to  the necessary binary files and Pascal units. This directory also contains. To do this, the Microsoft Ribbon Compiler (UICC.exe and UICCDLL.dll) is needed, which is part of the [Windows 7 SDK](https://www.microsoft.com/en-us/download/details.aspx?id=3138) and the Windows 8.1 SDK that ships with Visual Studio 2013 and later.
  * **Lib:** this directory contains the source code for the Windows Ribbon Framework for Delphi. You should add this directory to your Library Path in Delphi to make it available to all your Delphi projects. Alternatively, you can add this directory to the Search Path of individual Delphi projects to make the library only available to those projects.
  * **Samples:** this directory contains some sample applications that show how to work with the ribbon framework.
  * **Samples\Low Level:** contains Delphi translations of the ribbon samples that come with the [Windows 7 SDK](http://msdn.microsoft.com/en-us/windows/bb980924). These applications use the Microsoft Ribbon APIs directly to implement the ribbon functionality.
  * **Samples\Medium Level:** contains the same samples, but using the Delphi Ribbon Class Library instead of the MS Ribbon API. This approach should be more familiar to Delphi developers and cuts the amount of code needed to implement a ribbon by more than half. This directory also contains a Text Pad example, which shows how to create a WordPad-like application. This tutorial will show you how to create this application.

Now you are ready to start the tutorial, which involves the following steps:

  * [Design the ribbon using the Ribbon Designer.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Design-Ribbon)
  * [Specify Ribbon Commands.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Specify-Commands)
  * [Designing Ribbon Views.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Designing-Ribbon-Views)
  * [Ribbon Tabs.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Ribbon-Tabs)
  * [Context Popups.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Context-Popups)
  * [Other Ribbon Features.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Other-Ribbon-Features)
  * [Sizing & Scaling.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Sizing-&-Scaling)  
  * [Integrating with Delphi.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Integrating-with-Delphi)
  * [Executing Commands.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Executing-Commands)
  * [Other Command Types.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Other-Command-Types)
  * [Working with Galleries.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Working-with-Galleries)

[Next: Design the ribbon using the Ribbon Designer.](https://github.com/TurboPack/RibbonFramework/wiki/Tutorial:-Design-Ribbon)