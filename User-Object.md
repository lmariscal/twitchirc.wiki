In this tutorial we will be looking on how to manage a User.

**To get a User use the Method**
```java
User.getUser(String ign);
```

To see if its Mod
```java
User#.isMod(Channel channel);
```
And many other common commands in twitch like Ban, timeout, etc.

To see if the User is following a channel.
```java
User#.isFollowing(Channel channel);
```

To see if the User is subscribed to a channel.
_This Method is in test cause I cant test it, please send feedback_
```java
User#.isSubscribed(Channel channel);
```