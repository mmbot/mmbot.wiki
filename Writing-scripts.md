# Scripting

mmbot out of the box doesn't do too much, but it is an extensible, scriptable robot friend.

## Anatomy of script loading

There are three main sources to load scripts from:

* all scripts __bundled__ with your hubot installation under `scripts/` dir. You may need to initialise this dir with ```mmbot --init``` first
* __community scripts__ contributed to the [mmbot.scripts](http://mmbot.github.io/mmbot.scripts/catalog.html) repo and downloadable via the ```mmbot scripts``` and ```mmbot download script xxx``` commands
* scripts loaded from external __nuget packages__ in the `/packages` dir. These can be compiled ```IMMBotScript``` implementations or `.csx` files. mmbot will automatically probe these packages for scripts

There is also the scriptthis script which allows executing a script from a gist.

Instructions for writing your own scripts can be found below.

## Anatomy of a script

When you initialised your mmbot directory using `mmbot --init`, the generator also created a `scripts` directory. If you peek around there, you will see some examples of scripts. For a script to be a script, it needs to:

* live in a directory on the mmbot script load path (`/scripts`)
* be a `.csx` file
 
OR
 
* Be a compiled class that implements `IMMBotScript``` from the `mmbot.core` nuget package.
* Be located in a dll file that begins with "mmbot."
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

The `msg` parameter is, despite the name, an instance of [IResponse](/mmbot.core/Response.cs). With it, you can `Send` a message back to the room the `msg` came from, `Emote` a message to a room (If the given adapter supports it), or `Reply` to the person that sent the message. For example:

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

MMBot can make HTTP calls on your behalf to integrate & consume third party APIs. This can be through an instance of [HttpWrapper](/mmbot.Core/HttpWrapper.cs) available at `robot.Http`. The simplest case looks like:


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
```
