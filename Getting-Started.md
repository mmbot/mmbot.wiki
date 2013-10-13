To get started with mmbot, you can run from source or use NuGet and create your own runner.

# Running from source
1. Clone this repo or download the source and build the solution.
2. Modify the Program.cs file in the MMBot.Runner project to connect to your own chat app. - More info in [[Configuring mmbot]]

# Using NuGet
1. Create a console app.
2. From NuGet install either MMBot.Jabbr or MMBot.HipChat and replicate the Program.cs file in MMBot.Runner to setup and configure your own bot

# Why no scriptcs
I really wanted to be able to start mmbot from scriptcs but there are currently a number of blockers.

* One of the packages that scriptcs uses does not play nice with scriptcs.
* mmbot is itself a scriptcs host and there are conflicts in scriptcs assembly versioning when attempting to create an mmbot instance within the scriptcs environment.

Hopefully these can be resolved at some point so that we can just use a scriptcs setup.
