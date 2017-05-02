To add whispers to your bot, you will need the object of the Bot.
We will be doing this on the Bot class.

When a whisper is recived this method will be called, so you will overwrite it  
```java
	@Override
	public void onWhisper(User user, String message)
	{
		
	}
```

You can also send whispers with whisper("") but you will need to be in at least one channel to do this.
```java
	@Override
	public void onCommand(User user, Channel channel, String command) {
		if (command.equals("test")) {
			this.whisper(user, "This is a whisper");
		}
	}
```