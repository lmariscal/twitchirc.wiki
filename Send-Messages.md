###### We will be using the code from previous Tutorials.

You will need the object of the Bot.
We will be doing this on the Main class.
```java
bot.sendMessage("Hi, Im connected!", channel);
```
Complete code:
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
		Channel channel = bot.joinChannel("#channel");
		bot.sendMessage("Hi, Im connected!", channel);
		bot.start();
	}
}
```
***
#### Next Topic: 
[Reply to Messages](https://github.com/CavariuX/TwitchIRC/wiki/Reply-to-Messages-Commands)