In this tutorial we will be looking on how to manage a Channel.

**To get a Channeluse the Method**
```java
Channel.getChannel(String channel, TwitchBot bot);
```

To see if its Mod
```java
Channel#.isMod(User user);
```
And many other common commands in twitch like Ban, timeout, etc.
You can also host/unhost and alot of things, please check the documentation

To see if the User is following a channel.
```java
Channel#.isFollowing(User user);
```

To see if the User is subscribed to a channel.
_This Method is in test cause I cant test it, please send feedback_
```java
Channel#.isSubscribed(User user);
```

To see if the channel is Live and it will return a boolean
```java
Channel#.isLive();
```

You can get Info about the stream but first check if its live
```java
Channel#.getGame() | Channel#.getTitle();
```

_If you are new to Java or coding you may not be familiarized to Object# that means that you need a variable of that object to get that method_