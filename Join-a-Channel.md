###### We will be using the code from previous Tutorials.
To join a channel just use the bot method "joinchannel":
```java
bot.joinChannel("#channel");
```
You can join a channel when you want.  
**The channel should be all lowercase**

Complete Code:
```Java
package tk.cavariux.twitchirctest.Core;

import java.io.IOException;

import com.cavariux.twitchirc.Chat.Channel;

public class Main {

	public static void main(String[] args) {
		CavsBot bot = new CavsBot();
		bot.connect();
		bot.joinChannel("#channel");
		bot.start();
	}
}
```
***
#### Next Topic: 
[Send Messages](https://github.com/CavariuX/TwitchIRC/wiki/Send-Messages)