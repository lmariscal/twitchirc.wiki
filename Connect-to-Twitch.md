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
Complete Code:
```java
package tk.cavariux.twitchirctest.Core;

import java.io.IOException;

import tk.cavariux.twitchirc.Chat.Channel;

public class Main {

	public static void main(String[] args) {
		CavsBot bot = new CavsBot();
		try {
			bot.connect();
		} catch (IOException e) {
			e.printStackTrace();
		}
		bot.start();
	}
}
```
***
#### Next Topic: 
[Join a Channel](https://github.com/CavariuX/TwitchIRC/wiki/Join-a-Channel)