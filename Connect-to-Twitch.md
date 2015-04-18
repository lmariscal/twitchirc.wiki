###### We will be using the code from previous Tutorials.

You should follow this syntax or It will not work.
First make a try catch with a IOException (It means Twitch servers are down or your internet)          
Then start the bot.
```java
		try {
			bot.connect();
		} catch (IOException e) {
			e.printStackTrace();
		}
		//Join Channels and Method Calling
		bot.start();
```
***
#### Next Topic: 
Join a Channel