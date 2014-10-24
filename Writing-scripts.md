# Scripting

mmbot out of the box doesn't do too much, but it is an extensible, scriptable robot friend.

## Anatomy of script loading

There are three main sources to load scripts from:

* all scripts __bundled__ with your mmbot installation under `scripts/` dir. You may need to initialise this dir with ```mmbot --init``` first
* __community scripts__ contributed to the [mmbot.scripts](http://mmbot.github.io/mmbot.scripts/catalog.html) repo and downloadable via the ```mmbot scripts``` and ```mmbot download script xxx``` commands
* scripts loaded from external __nuget packages__ in the `/packages` dir. These can be compiled ```IMMBotScript``` implementations or `.csx` files. mmbot will automatically probe these packages for scripts

There is also the scriptthis script which allows executing a script from a gist.

When writing scripts (or even when you run mmbot for real) you can tell the bot to watch for file changes and automatically reload scripts. Just run mmbot like this
```
mmbot --watch
```

Instructions for writing your own scripts can be found below.

## Anatomy of a script

When you initialised your mmbot directory using `mmbot --init`, the generator also created a `scripts` directory. If you peek around there, you will see some examples of scripts. For a script to be a script, it needs to:

* live in a directory on the mmbot script load path (`/scripts`)
* be a `.csx` file
 
OR
 
* Be a compiled class that implements `IMMBotScript``` from the `mmbot.core` nuget package.
* Be located in a dll file that begins with "mmbot." or has ".mmbot." somewhere in the filename
* Be located in a NuGet package in the `packages` folder beside the mmbot.exe file

For .csx scripts, your script must have a `Require` statement as below.

```C#
var robot = Require<Robot>();
```

And this is where the awesomeness begins...

## Hearing and responding

Since this is a chat bot, the most common interactions are based on messages. MMBot can `hear` messages said in a room or `respond` to messages directly addressed at it. Both methods take a regular expression and a callback function as parameters. For example:

```c#

var robot = Require<Robot>();

robot.Hear("badger", msg => {
    # your code here
});

robot.Respond("open the pod bay doors", msg => {
    # your code here
});
```

The `robot.Hear("badger", ...` callback is called anytime a message's text matches. For example:

* Stop badgering the witness
* badger me
* what exactly is a badger anyways

The `robot.Respond("open the pod bay doors", ...` callback is only called for messages that are immediately preceded by the robot's name or alias. If the robot's name is HAL and alias is /, then this callback would be triggered for:

*  hal open the pod bay doors
* HAL: open the pod bay doors
* @HAL open the pod bay doors
* /open the pod bay doors

It wouldn't be called for:

* HAL: please open the pod bay doors
   *  because its `respond` is bound to the text immediately following the robot name
*  has anyone ever mentioned how lovely you are when you open pod bay doors?
   * because it lacks the robot's name

## Send & reply

The `msg` parameter is, despite the name, an instance of [IResponse](https://github.com/mmbot/mmbot/blob/master/MMBot.Core/Response.cs). With it, you can `Send` a message back to the room the `msg` came from, `Emote` a message to a room (If the given adapter supports it), or `Reply` to the person that sent the message. For example:

```c#
var robot = Require<Robot>();

robot.Hear("badger", msg => {
    msg.Send("Badgers? BADGERS? WE DON'T NEED NO STINKIN BADGERS");
});

robot.Respond("open the pod bay doors", msg => {
    msg.Reply("I'm afraid I can't let you do that.");
});


robot.Hear("I like pie", msg => {
    msg.Emote("makes a freshly baked pie");
});
```

The `robot.Hear("badger", ...` callback sends a message exactly as specified regardless of who said it, "Badgers? BADGERS? WE DON'T NEED NO STINKIN BADGERS".

If a user Dave says "HAL: open the pod bay doors", `robot.Respond("open the pod bay doors", ...` callback sends a message "Dave: I'm afraid I can't let you do that."

NOTE: This behavior for msg.Reply is only relevant to the XmppAdapter.  Other adapters do not nessecarily prepend the User's name to a reply message.  If your adapter does not, you may, however, do

```c#
var robot = Require<Robot>();

robot.Respond("open the pod bay doors", msg => {
    msg.Reply(msg.Message.User.Name + " I'm afraid I can't let you do that.");
});
```



## Capturing data

So far, our scripts have had static responses, which while amusing, are boring functionality-wise. `msg.Match` has the result of `match`ing the incoming message against the regular expression. This is just a [Regex thing](http://msdn.microsoft.com/en-us/library/system.text.regularexpressions.regex(v=vs.110).aspx), which ends up being an array with index 0 being the full text matching the expression. If you include capture groups, those will be populated `msg.Match`. For example, if we update a script like:

```c#
robot.Respond("open the (.*) doors", msg => {
    # your code here
});
```

If Dave says "HAL: open the pod bay doors", then `msg.Match[0]` is "open the pod bay doors", and `msg.Match[1]` is just "pod bay". Now we can start doing more dynamic things:

```c#
robot.Respond("open the (.*) doors", msg => {
    var doorType = msg.match[1]
    if(doorType == "pod bay")
      msg.Reply("I'm afraid I can't let you do that.");
    else
      msg.Reply(string.Format("Opening {0} doors", doorType));
});
```

## Making HTTP calls

MMBot can make HTTP calls on your behalf to integrate & consume third party APIs. This can be through an instance of [HttpWrapper](https://github.com/mmbot/mmbot/blob/master/MMBot.Core/HttpWrapper.cs) available at `robot.Http`. The simplest case looks like:


```c#
robot.Http("https://midnight-train")
  .Get((err, res, body) => {
     # your code here
  });
});
```

`err` is an error encountered on the way, if one was encountered. You'll generally want to check for this and handle accordingly:

```c#
robot.Http("https://midnight-train")
  .Get((err, res, body) => {
    if(err != null) {
      msg.Send("Encountered an error :( " + err);
      return;
    }
    # your code here, knowing it was successful
});
```

`res` is an instance of .Nets [HttpResponseMessage](http://msdn.microsoft.com/en-us/library/system.net.http.httpresponsemessage(v=vs.110).aspx). Most of the methods don't matter as much when using node-scoped-http-client, but of interest are `StatusCode` and `Headers`. Use `StatusCode` to check for the HTTP status code, where usually non-200 means something bad happened. Use `Headers` for peeking at the header, for example to check for rate limiting:

```c#
robot.Http("https://midnight-train")
  .Get((err, res, body) => {
      # pretend there's error checking code here

      if(res.StatusCode != HttpStatusCode.OK){
        msg.Send("Request didn't come back HTTP 200 :(");
        return;
      }

      if(res.Headers["X-RateLimit-Limit"] != null && int.Parse(res.Headers["X-RateLimit-Limit"] < 1){
        msg.Send("Rate Limit hit, stop believing for a while");
      }

      # rest of your code
  });
```
`body` is the response's body as a string, the thing you probably care about the most:

```c#
  robot.Http("https://midnight-train")
    .Get((err, res, body) => {
      # error checking code here

      msg.Send"Got back " + body);
  });
```

### JSON

If you are talking to APIs, there are helpers for dealing with JSON or Xml. When making the `robot.Http` call, you can use the `GetJson()` or `GetXml()` overloads:

```c#
  robot.Http("https://midnight-train")
    .header('Accept', 'application/json')
    .GetJson((err, res, body) => {
      # error checking code here

      msg.Send(body["passenger"].ToString() + " taking midnight train going " + body["destination"].ToString());
  });
```

### XML

As above you can use the `GetXml()` overload. Check the sample scripts and script catalog for usage.

### Screen scraping

For those times that there isn't an API, there's always the possibility of screen-scraping. For this you can use the `GetHtml()` overload which returns an HtmlDocument from the Html Agility Pack.


## Random

A common pattern is to hear or respond to commands, and send with a random funny image or line of text from an array of possibilities. It's annoying to do this in out of the box, so mmbot includes a convenience method:

```c#
var lulz = new []{"lol", "rofl", "lmao"};

msg.Send(msg.Random(lulz));
```

## Topic

Mmbot can react to a room's topic changing, assuming that the adapter supports it.

```c#
  robot.Topic( msg => {
    msg.Send(msg.Message.Text + "? That's a Paddlin'");
  });
```

## Entering and leaving

Mmbot can see users entering and leaving, assuming that the adapter supports it.

```c#
var enterReplies = new []{"Hi", "Target Acquired", "Firing", "Hello friend.", "Gotcha", "I see you"};
var leaveReplies = new []{"Are you still there?", "Target lost", "Searching"};

  robot.Enter(msg => {
    msg.Send(msg.Random(enterReplies));
  });
  robot.Leave(msg => {
    msg.Send(msg.random(leaveReplies));
  });
```

## Configuration variables

Mmbot can access the configuration of the environment he's running in, normally this would be the mmbot.ini file, using robot.GetConfigVariable("MMBOT_SECTION_KEY"). This can be used to configure how scripts are run, with the convention being to use the `MMBOT_SECTION_KEY` format e.g. `MMBOT_JABBR_USERNAME`.

```c#
var answer = robot.GetConfigVariable("MMBOT_LIFE_ANSWER_TO_THE_ULTIMATE_QUESTION_OF_LIFE_THE_UNIVERSE_AND_EVERYTHING");

robot.Respond("what is the answer to the ultimate question of life", msg => {
    msg.Send( answer + ", but what is the question?");
});
```

Take care to make sure the script can load if it's not defined, give the Mmbot developer notes on how to define it, or default to something. All unhandled script exceptions are caught and logged. When possible and when it makes sense to, having a script work without any other configuration is preferred.

Here we can default to something:

```c#
answer = robot.GetConfigVariable("MMBOT_LIFE_ANSWER_TO_THE_ULTIMATE_QUESTION_OF_LIFE_THE_UNIVERSE_AND_EVERYTHING") ??  "42";

robot.Respond("what is the answer to the ultimate question of life", msg => {
    msg.Send( answer + ", but what is the question?");
});
```

And lastly, we can log the problem:

```c#
answer = robot.GetConfigVariable("MMBOT_LIFE_ANSWER_TO_THE_ULTIMATE_QUESTION_OF_LIFE_THE_UNIVERSE_AND_EVERYTHING")

if(answer == null){
  robot.Logger.Error("The config variable MMBOT_LIFE_ANSWER_TO_THE_ULTIMATE_QUESTION_OF_LIFE_THE_UNIVERSE_AND_EVERYTHING is not defined");
}
else {
  robot.Respond("what is the answer to the ultimate question of life", msg => {
      msg.Send( answer + ", but what is the question?");
  });
}
```

## Dependencies

Mmbot uses [NuGet](http://nuget.org) to manage its dependencies. To add additional packages, add them via the command line using Nuget but make sure they go into the packages folder. For example, to add Octokit from the mmbot instance directory (the one that contains scripts and mmbot.ini), it'd look like:

```
nuget install Octokit -o packages
```

The `-o packages` parameter instructs NuGet to put the packages in the child `packages` folder.

## HTTP Listener

Mmbot includes support for an [Owin](http://owin.org) web framework to serve up HTTP requests called the Router. It listens on the port specified by the `MMBOT_ROUTER_PORT` configuration variable, and defaults to 80. To use the router you will first need to install a router package. For Nancy install the `mmbot.Router.Nancy` package using `nuget install mmbot.Router.Nancy -o packages`. An instance of a Nancy application is available at `robot.Router`. 

The most common use of this is for providing HTTP end points for services with webhooks to push to, and have those show up in chat.

```c#

  robot.Router.Post("/mmbot/chatsecrets/{room}", context => {
    var room = req.Params()["room"]
    var data = context.ReadBodyAsJson()
    var secret = data["secret"].ToString();

    robot.Speak(room, "I have a secret: " + secret);
  });
```

## Events

Mmbot can also respond to events which can be used to pass data between scripts. This is done by emulating node.js's [EventEmitter](http://nodejs.org/api/events.html#events_class_events_eventemitter) with `robot.Emit` and `robot.On`.

One use case for this would be to have one script for handling interactions with a service, and then emitting events as they come up. For example, we could have a script that receives data from a GitHub post-commit hook, make that emit commits as they come in, and then have another script act on those commits.

```c#
  robot.Router.Post("/mmbot/gh-commits", context => {
    robot.Emit("commit", new Dictionary<string, string> {
        {"User","mmbot user object"},
        {"Repo", "https://github.com/github/mmbot"},
        {"Hash", "2e1951c089bd865839328592ff673d2f08153643"}
    }
  });
```

```c#

  robot.On<Dictionary<string, string>>("commit", commit => {
    robot.Send(commit["User"], "Will now deploy " + commit["Hash"] + " from " + commit["Repo"] + "!");
    #deploy code goes here
  });
```

If you provide an event, it's highly recommended to include a mmbot user or room object in its data. This would allow for mmbot to notify a user or room in chat.

## Documenting Scripts

Mmbot scripts can be documented with comments at the top of their file, for example:

```c#
/**
* <description>
*     Interfaces with the Giphy API
* </description>
*
* <configuration>
*     MMBOT_GIPHY_APIKEY
* </configuration>
*
* <commands>
*     mmbot gif me &lt;query&gt; - Returns an animated gif matching the requested search term.
* </commands>
* 
* <notes>
*     Ported from https://github.com/github/hubot-scripts/blob/master/src/scripts/giphy.coffee
* </notes>
* 
* <author>
*     PeteGoo
* </author>
*/
```

The most important and user facing of these is `commands`. At load time, mmbot looks at the `commands` section of each scripts, and build a list of all commands. The included `help.csx` lets a user ask for help across all commands, or with a search. Therefore, documenting the commands make them a lot more discoverable by users.

When documenting commands, here are some best practices:

* Stay on one line. Help commands get sorted, so would insert the second line at an unexpected location, where it probably won't make sense.
* Refer to the Mmbot as mmbot, even if your mmbot is named something else. It will automatically be replaced with the correct name. This makes it easier to share scripts without having to update docs.
* For `robot.Respond` documentation, always prefix with `mmbot`. Mmbot will automatically replace this with your robot's name, or the robot's alias if it has one
* Check out how man pages document themselves. In particular, brackets indicate optional parts, '...' for any number of arguments, etc.

The other sections are more relevant to developers of the bot, particularly dependencies, configuration variables, and notes. All contributions to [mmbot.scripts](https://github.com/mmbot/mmbot.scripts) should include all these sections that are related to getting up and running with the script.

## Persistence

Mmbot has an in-memory key-value store exposed as `robot.Brain` that can be
used to store and retrieve data by scripts.

```c#
  robot.Respond("have a beer", msg => {
    // Get number of beers had (coerced to a number).
    var beersHad = robot.Brain.Get<int>("totalBeers").Result

    if(beersHad > 4) 
    {
      msg.Reply("I'm too drunk..");
    }
    else 
    {
      msg.Reply("Sure!")''

      robot.Brain.Set("totalBeers", beersHad + 1);
    }
```