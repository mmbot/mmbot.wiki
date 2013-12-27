#Powershell Scripts

An optional powershell package is available to provide the option to execute powershell commands from mmbot.

First add the powershell package to your mmbot working directory using nuget:

`nuget install MMBot.Powershell -o packages`

Next you can add the two scripts to you scripts folder.  If you are using the MMBot.Scriptit package you can run:

`mmbot scriptthat https://gist.github.com/jamessantiago/8143492`

and

`mmbot scriptthat https://gist.github.com/jamessantiago/8143499`

You can also manually download the gists and save to your scritps folder.

##Powershell.csx

`mmbot powershell <command> - Executes a powershell command.`

This script will give you the ability to execute any powershell command.  It can be quite dangerous but if you have control over the chat server/room then it's up to you.  If you are unsure then you should not use this script and use the PowershellModule.csx instead.

##PowershellModule.csx

`mmbot powershell module <module> <parameters> - Executes a powershell module from the [MMBOT_POWERSHELL_SCRIPTSPATH] path.`

This script offers a little more control by restricting what can be run according to a specified script directory.  You'll need to create the following key in your mmbot.ini file:

`MMBOT_POWERSHELL_SCRIPTSPATH`

Example:

    [POWERSHELL]
    SCRIPTSPATH = D:\PsScripts

Inside you powershell scripts folder you'll need to create powershell modules or .psm1 files.  See the following as an example:

https://gist.github.com/jamessantiago/8148369

##Return Types

Currently output is limited to string objects or objects with a reasonable ToString method.  This means that returning psobjects in powershell such as an array of objects will likely not display how you want it to.  You can use the out-string powershell commandlet to get around this.