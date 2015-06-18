_Make a Class with the name of your Bot (This Case "CavsBot") and Extend it to **TwitchBot**._

```java
package tk.cavariux.twitchirctest.Core;

import com.cavariux.twitchirc.Core.TwitchBot;

public class CavsBot extends TwitchBot
{
}
```
Get an Oauth Key from twitchapps: [twitchapps.com/tmi/](http://twitchapps.com/tmi/) your OauthKey may Look like this: "oauth:9kvd020oj3wgcrsyafoaofrt3uv7bi"       
Then Make a constructor with your Username and your OauthKey:
```java
public CavsBot ()
{
	this.setUsername("YourUsername");
	this.setOauth_Key("YourOauthKey");
}
```

Then Make a Main Class with and create an Object of your Bot
```java
package tk.cavariux.twitchirctest.Core;

public class Main {

	public static void main(String[] args) {
		CavsBot bot = new CavsBot();
	}

}
```

***
#### Next Topic: 
[Connect to Twitch](https://github.com/CavariuX/TwitchIRC/wiki/Connect-to-Twitch)