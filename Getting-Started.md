To get started with mmbot, you can run from source or use NuGet and create your own runner.


# Running from Chocolatey
The best plan is to use [chocolatey](https://chocolatey.org/)...

```PowerShell
# install scriptcs if you like. mmbot includes what it needs from scriptcs but it makes package installation easier
cinst scriptcs

# chocolatey can install mmbot globally
cinst mmbot

# Now create a folder to host the scripts and config, then from that dir...
mmbot --init

# You're ready to go...
mmbot


```

When you need an adapter to talk to your chat rooms

```PowerShell
scriptcs install mmbot.jabbr
```
or if you don't have scriptcs...
```PowerShell
nuget install mmbot.jabbr -o packages
```

When you want a script that is in nuget

```PowerShell
scriptcs install mmbot.scriptit
```
...or simply drop the .csx file in the "scripts" folder
...or even better use the scriptthis and scriptthat scripts to input them inline or pull from a gist!!!

To configure the bot read [[Configuring mmbot]]

# Running from source
1. Clone this repo or download the source and build the solution.
2. Run the mmbot project. - More info in [[Configuring mmbot]]

# Why no launching from scriptcs
I really wanted to be able to start mmbot from scriptcs but there are currently a number of blockers.

* One of the packages that scriptcs uses does not play nice with scriptcs.
* mmbot is itself a scriptcs host and there are conflicts in scriptcs assembly versioning when attempting to create an mmbot instance within the scriptcs environment.

Hopefully these can be resolved at some point so that we can just use a scriptcs setup.