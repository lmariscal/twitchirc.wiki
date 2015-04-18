###### We will be using the code from previous Tutorials.
To join a channel just use the bot method "joinchannel":
```java
bot.joinChannel("#channel");
```
You can join a channel when you want.

Complete Code:
```Java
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
		bot.joinChannel("#channel");
		bot.start();
	}
}
```
***
#### Next Topic: 
[Send Messages](https://github.com/CavariuX/TwitchIRC/wiki/Send-Messages)