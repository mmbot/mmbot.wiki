To configure mmbot to join your chatroom and respond to messages follow the steps below for your platform.

* [How Configuration Works](#how-configuration-works)
* [Configuring Jabbr](#configuring-jabbr)
* [Configuring HipChat](#configuring-hipchat)
* [Configuring XMPP](#configuring-xmpp)
* [Configuring Slack](#configuring-slack)
* [Configuring the Nancy Router](#configuring-the-nancy-router)
* [Configuring the Redis Brain](#configuring-the-redis-brain)
* [Configuring NuGet](#configuring-nuget)
 
# How configuration works
In mmbot configuration can be done using the mmbot.ini file, environment variables or by passing key/value parameters to the mmbot Robot in code. When mmbot tries to resolve a configuration variable it will always look in the values passed to it in the ini file or code first then in the environment variable.

The mmbot.ini file is created when you run `mmbot --init` to initialize an mmbot 'instance' directory. The instance directory will contain your mmbot.ini configuration file, scripts and nuget packages.

The ini file approach maps a section and key to the following runtime key: MMBOT_[SECTION]_[KEY]

Below is the basic robot name configuring the bot name in command. e.g. `mmbot: echo hi`

```c#

[ROBOT]
NAME=mmbot

```

Below is an example mmbot.ini file for configuring mmbot. This need to reside in the working directory.

```
[JABBR]
HOST = https://jabbr.net/
NICK = mmbot
PASSWORD = password
ROOMS = mmbottest,markermetro
```

Below is the equivalent example of configuring the mmbot robot in code. 

```c#
var config = new Dictionary<string, string>
                {
                    {"MMBOT_JABBR_HOST", "https://jabbr.net/"},
                    {"MMBOT_JABBR_NICK", "mmbot"},
                    {"MMBOT_JABBR_PASSWORD", password},
                    {"MMBOT_JABBR_ROOMS", "mmbottest,markermetro"}
                };

var robot = Robot.Create<JabbrAdapter>("mmbot", config, LoggerConfigurator.GetConsoleLogger(LogLevel.Info));
```

Below are instructions on configuring adapters (chat rooms). Note, you can use multiple adapters at the same time.

# Configuring jabbr
[Jabbr](http://about.jabbr.net/) is a chatroom platform built using of Microsoft ASP.Net SignalR by David Fowler. You can host your own instance of jabbr or use the free one at http://jabbr.net

Firstly create an account on your jabbr instance using the built-in authentication (not via google, twitter etc.)

Install the mmbot.jabbr adapter from nuget by running the following in your instance directory
```
nuget install mmbot.jabbr -o packages
```
In your runner you need to provide the following configuration parameters

* MMBOT_JABBR_HOST - The hostname of your jabbr instance or the full URL of the jabbr root on your web server without the scheme e.g. jabbr.net or myhost.com/jabbr
* MMBOT_JABBR_NICK - The username of the bot e.g. mmbot
* MMBOT_JABBR_PASSWORD - The bot account password.
* MMBOT_JABBR_ROOMS - a comma delimited list of rooms for mmbot to join e.g. ROOM1,ROOM2,ROOM3
* MMBOT_JABBR_LOGROOMS - an optional comma delimited list of rooms for mmbot to join and post log messages to

# Configuring HipChat
[HipChat](http://www.hipchat.com) HipChat is a commercial product that is free for up to 5 users on their hosted site with paid options for more users. The HipChat implementation in mmbot uses XMPP.

Firstly create an account on HipChat, edit the user profile of the user from Account Settings and set a simple nickname (mention name) like "mmbot". Then use the following link to get the APIv2 authorization token for your account, substituting your sub domain. 

https://YOUR_SUBDOMAIN.hipchat.com/account/api

On that page will be your APIv2 token. You will need that, the email address and password for the account.

Install the mmbot.hipchat adapter from nuget by running the following in your instance directory
```
nuget install mmbot.hipchat -o packages
```

Now use the following configuration variables to setup mmbot.

* MMBOT_HIPCHAT_EMAIL - The email address used to sign into HipChat
* MMBOT_HIPCHAT_PASSWORD - The account password
* MMBOT_HIPCHAT_AUTHTOKEN - The API token from the above link

An example configuration would be:

```
[HIPCHAT]
EMAIL = mmbot@botmail.com
PASSWORD = mysecretpassword
AUTHTOKEN = jTuaEXYy8drTGbabHMYfWsciivNpNxkKbv6f5ov
```

# Configuring XMPP

The XMPP adapter is primarily designed to be a direct line of communication as opposed to a shared chat environment. The idea is that you can use this adapter to send mmbot direct messages that you wouldn't want to pollute your main chat room with. e.g. starting builds, ad-hoc queries.

The XMPP adapter has been tested against Google Talk.

Firstly setup a google talk account for mmbot, sign into hangouts and add the people you wish mmbot to chat with manually. (In the future this step could be automated by recognising pre-defined domains but an issue would still remain with google apps accounts as the contact's real email address is not used in the XMPP jid name).

Install the mmbot.xmpp adapter from nuget by running the following in your instance directory
```
nuget install mmbot.xmpp -o packages
```

Use the following configuration parameters:

* MMBOT_XMPP_HOST -  Typically gmail.com or your google apps domain e.g. mydomain.com
* MMBOT_XMPP_CONNECT_HOST - in the case of GTalk this is always talk.google.com
* MMBOT_XMPP_USERNAME - the part of mmbot's email address before the @
* MMBOT_XMPP_PASSWORD - the password
* MMBOT_XMPP_CONFERENCE_SERVER - specifies the conference server to use if joining a room
* MMBOT_XMPP_ROOMS - A comma separated list of room names that mmbot should join
* MMBOT_XMPP_LOGROOMS - A comma separated list of room names that mmbot should join and post log messages to

# Configuring Slack
[Slack](http://slack.com) is a pretty awesome realtime messaging platform by some ex-Flickr guys.

The current version of the Slack adapter is a port of the [Hubot script written by Tiny Spec](https://github.com/tinyspeck/hubot-slack) (the makers of Slack). 

* Add a Hubot integration in your Slack instance from the integrations menu
* Set the Hubot URL in the integrations page to your hubot url with a path of **"/Slack/"** e.g. http://pathto.myhubot.com:8080/Slack/
* install the mmbot.slack nuget package from your instance directory using 
```
nuget install mmbot.slack -o packages
```
* If you haven't already you will also need to install a router as the Slack adapter used WebHooks to get messages from Slack. Checkout the Configuring the Nancy Router section for more info.
```
nuget install mmbot.router.nancy -o packages
```
* Copy the hubot configuration section, strip the `HUBOT_SLACK_` from the keys and paste it into your mmbot.ini file under the `[SLACK]` section e.g.

```
[SLACK]
TOKEN=tH3T0k3nFr0m5l4ck
TEAM=myslackteam
BOTNAME=mmbot
```

To really get the most out of Slack you should using the post message api and set up the "Slash Commands" integration type. The post message api approach makes posting messages more reliable and requires a user token from the api documentation page (https://api.slack.com/ under the Authentication section). The Slash Commands allows mmbot to reply to /mmbot so that your messages to him don't appear but also this approach works in private rooms and DMs in the SlackBot channel.

The extra config looks like:
```
USEPOSTMESSAGE = true
USERTOKEN = xoxp-654654323132-4554643645-686454-4534
COMMANDTOKENS = JKLNHknsdfnz07aworetnadfg890
```

# Configuring the Nancy Router
The Router is an http server that is hosted in mmbot for the purpose of servicing web hooks and hosting apis. This is required for certain functionality like GitHub notifications and the Slack adapter. Configuration is as such

Install the nuget package:
```
nuget install mmbot.router.nancy -o packages
```
Then add the following config to the mmbot.ini
```
[ROUTER]
ENABLED = true
NAME = Nancy
HOSTNAME = my.hostname.com
PORT = 8080
```

And you're done. Remember to open firewalls etc then go checkout the [[Writing Scripts]] section for info on how to host your http endpoints in mmbot.

# Configuring the Redis Brain
The 'Brain' is a key-value store used by mmbot to store arbitrary bits of data. By default this uses Akavache to place json files in the Brain folder. You can however switch this out for Redis if you so choose. On windows the installation is as follows.

* Use chocolatey to install Redis `cinst redis-64`
* Follow the instructions to [install redis as a windows service](https://github.com/kcherenkov/redis-windows-service) (optional) 
* Install the redis brain nuget package `nuget install mmbot.redisbrain -o packages`
* Enter the following configuration for the brain
```
[BRAIN]
NAME = REDIS
```

Now all [calls to the Brain](Writing-scripts#persistence) should persist to Redis.

# Configuring NuGet
As of version 0.9.8.2 mmBot supports using NuGet to manage your more complicated scripts that are written using IMMBotScript and uploaded to a NuGet feed rather than .csx scripts . It also allows you to add new adapters, brains, or other mmBot plugins/scripts using mmBot itself rather than Chocolatey or NuGet from the command line.

* Enter the following configuration for the NUGET section of mmBot.ini to define your package sources:

```
[NUGET]
REPOS = <repo url 1>,<repo url 2>,etc.
#no spaces between feed names, just commas.
```

*  Enter the following configuration in the NUGET section to tell mmBot whether to automatically restart after updating a package, or to wait until explicitly told to restart:
```
RESET = <true|false>
```

* Enter the following configuration in the NUGET section to give mmBot aliases to use for your packages:

```
PACKAGE_ALIASES = <alias 1>=<packageName 1>,<alias 2>=<packageName 2>,etc.
#no spaces between aliases, just commas
```

This allows you to alias a package that looks something like "\<CompanyName\>.DevOps.Automation.mmBot.Scripts" to "\<CompanyName Abbreviation\>Scripts" so that you can update them by just typing "mmBot update package \<CompanyName Abbreviation\>Scripts restart" rather than the full namespace of the NuGet package.