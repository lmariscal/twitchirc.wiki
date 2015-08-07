###### We will be using the code from previous Tutorials.

You should follow this syntax or It will not work.       Connect the bot with TwitchBotC#.connect();
Then start the bot.
```java
		bot.connect();
		//Join Channels and Method Calling
		bot.start();
```
Complete Code:
```java
package tk.cavariux.twitchirctest.Core;

import java.io.IOException;

import com.cavariux.twitchirc.Chat.Channel;

public class Main {

	public static void main(String[] args) {
		CavsBot bot = new CavsBot();
	        bot.connect();
		bot.start();
	}
}
```
***
#### Next Topic: 
[Join a Channel](https://github.com/CavariuX/TwitchIRC/wiki/Join-a-Channel)