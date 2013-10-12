To configure mmbot to join your chatroom and respond to messages follow the steps below for your platform.

# How configuration works
In mmbot configuration can be done using environment variables or by passing key/value parameters to the mmbot Robot in code. When mmbot tries to resolve a configuration variable it will always look in the values passed to it in code first then in the environment variable.

Below is an example of configuring the mmbot robot in code.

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

# Configuring jabbr
[Jabbr](http://about.jabbr.net/) is a chatroom platform built using of Microsoft ASP.Net SignalR by David Fowler. You can host your own instance of jabbr or use the free one at http://jabbr.net

Firstly create an account on your jabbr instance using the built-in authentication (not via google, twitter etc.)

In your runner you need to provide the following configuration parameters

* MMBOT_JABBR_HOST - The hostname of your jabbr instance or the full URL of the jabbr root on your web server without the scheme e.g. jabbr.net or myhost.com/jabbr
* MMBOT_JABBR_NICK - The username of the bot e.g. mmbot
* MMBOT_JABBR_PASSWORD - The bot account password.
* MMBOT_JABBR_ROOMS - a comma delimited list of rooms for mmbot to join e.g. ROOM1,ROOM2,ROOM3

# Configuring HipChat
[HipChat](http://www.hipchat.com) Hipchat is a commercial product that is free for up to 5 users on their hosted site with paid options for more users. The HipChat implementation in mmbot uses XMPP.

Firstly create an account on HipChat, edit the user profile of the user from Account Settings and set a simple nickname (mention name) like "mmbot" then use the following link to get the XMPP credentials for your account, substituting your sub domain. https://YOUR_SUBDOMAIN.hipchat.com/account/xmpp

Now use the following configuration variables to setup mmbot.

* MMBOT_HIPCHAT_HOST - The Chat "Connect Host" from the above link without scheme etc. e.g. chat.hipchat.com
* MMBOT_HIPCHAT_CONFHOST - The "Conference (MUC) domain"
* MMBOT_HIPCHAT_NICK - The nickname of the user which the bot should respond to e.g. mmbot
* MMBOT_HIPCHAT_ROOMNICK - The "Room nickmname" value. Typically the full name of the user.
* MMBOT_HIPCHAT_USERNAME - The username from the above link
* MMBOT_HIPCHAT_PASSWORD - The account password
* MMBOT_HIPCHAT_ROOMS - A comma delimited list of rooms for mmbot to join e.g. ROOM1,ROOM2,ROOM3

