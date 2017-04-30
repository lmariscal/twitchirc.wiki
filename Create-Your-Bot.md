_Make a Class with the name of your Bot (This Case "CavsBot") and Extend it to **TwitchBot**._

##### TwitchIRC
```java
package tk.cavariux.twitchirctest.Core;

import com.cavariux.twitchirc.Core.TwitchBot;

public class CavsBot extends TwitchBot
{
}
```

##### Light-TwitchIRC
```java
package tk.cavariux.twitchirctest.Core;

import com.cavariux.twitchirc.Core.LightTwitchBot;

public class CavsBot extends LightTwitchBot
{
}
```
Get an Oauth Key from twitchapps: [twitchapps.com/tmi/](http://twitchapps.com/tmi/) your OauthKey may Look like this: "oauth:9kvd020oj3wgcrsyafoaofrt3uv7bi"       
Then Make a constructor with your Username and your OauthKey:
```java
public CavsBot ()
{
	this.setUsername("YourUsername"); //this.setUsername("CavsBot"); 
	this.setOauth_Key("YourOauthKey"); //this.setOauth_Key("oauth:9kvd020oj3wgcrsyafoaofrt3uv7bi");
}
```

Then Make a Main Class and create an Object of your Bot
```java
package tk.cavariux.twitchirctest.Core;

public class Main {

	public static void main(String[] args) {
		CavsBot bot = new CavsBot();
	}

}
```
_I changed the imports from 'tk.cavariux' to 'com.cavariux' cause I bought the domain_

***
#### Next Topic: 
[Connect to Twitch](https://github.com/CavariuX/TwitchIRC/wiki/Connect-to-Twitch)