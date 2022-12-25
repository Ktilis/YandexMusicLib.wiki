# Methods
## Account.expirements()
**This method shows whether your account is involved in Yandex experiments. Authorization is required.**

### Throws
* IOException
* InterruptedException
* ExecutionException
* NoTokenFoundException

### Returns
<details><summary>Class org.json.JSONObject</summary>
<pre>
{"invocationInfo":{"hostname":"music-stable-back-vla-55.vla.yp-c.yandex.net","req-id":"8452358923523523572-03492849284923423948","exec-duration-millis":"5"},"result":{" iOSShareStickerNew":"on"," webAutoPaywall ":"default","2022":"default","3dsRubilnik":"default","100":"default","AA_UseDeviceId":"default","ABTestIds":"","AddMissingTempCachedIdToHistory":"default","AdnroidNezabudni":"default","AndroidAppThemeAsyncLoader_Dev":"default","AndroidArtistsPlaylists":"on","AndroidAudioFocusRequesterRefactorExperiment_Dev":"default","AndroidAudioOutputLogs":"default","AndroidAudiobooksSection":"on","AndroidAutoLikeFix_Dev":"on","AndroidChartTrackCell":"on","AndroidCollectionEpisodes":"on","AndroidContentBlinkingFixToggle_Dev":"default","AndroidContextSearch":"on","AndroidDoNotPauseYoutubeExperiment_Dev":"default","AndroidFamilyAlert":"default","AndroidFamilyPlus":"default" A lot of text

</pre>
</details>

### Example 1

```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.getTokenWithPassword("login", "pass");
        try {
            System.out.println(Account.expiriments().get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### Example 2

```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.setToken("your_token");
        try {
            System.out.println(Account.expiriments().get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

## Account.promocode(String promocode, String language)
**Allows you to activate promotional codes in your account. Autorization required.**

### Arguments
* **String promocode** - Promotional code to be activated.
* **String language** - The language in which the response from JSON will be. There are following options: en, ru, uz, uk, kk, hy.

### Throws
* IOException
* ExecutionException
* InterruptedException
* NoTokenFoundException

### Returns
<details><summary>Class org.json.JSONObject</summary>
<pre>
{
  "invocationInfo": {
    "hostname": "music-stable-back-vla-59.vla.yp-c.yandex.net",
    "req-id": "40950345348634683946346",
    "exec-duration-millis": "176"
  },
  "result": {
    "status": "code-not-exists",
    "statusDesc": "Подарочный код не существует.",
    "accountStatus": {
      "account": {
        "now": "2022-05-05T19:34:35+06:00",
        "uid": 45435435,
        "login": "gfhfghh",
        "region": 633456345,
        "fullName": "lkdflskfglskff",
        "secondName": "dsfsdfsdfds",
        "firstName": "fgdfsdgfg",
        "displayName": "dfsgahdafhdsfh",
        "serviceAvailable": true,
        "hostedUser": false
      },
      "permissions": {
        "until": "425234624tyfsdgasgdfgx",
        "values": [
          "landing-play",
          "feed-play",
        ],
        "default": [
          "landing-play",
        ]
      },
      "subscription": {
        "autoRenewable": [
          {
            "expires": "2453h6453643645634564356
            "vendor": "Yandex",
            "vendorHelpUrl": "https://www.yandex.ru/support/music-app/subscription.xml",
            "productId": "ru.yandex.mobile.music.1month.autorenewable.native.app.1month.trial.plus.kz",
            "product": {
              "productId": "ru.yandex.mobile.music.1month.autorenewable.native.app.1month.trial.plus.kz",
              "type": "subscription",
              "commonPeriodDuration": "P1M",
              "trialPeriodDuration": "P1M",
              "duration": 30,
              "trialDuration": 30,
              "price": {
                "amount": 849.0,
                "currency": "KZT"
              },
              "plus": true,
              "feature": "new-plus",
              "features": [
                "basic-music",
                "basic-kinopoisk",
                "basic-plus"
              ],
              "debug": false
            },
            "orderId": 45h23453562,
            "finished": false
          }
        ],
        "nonAutoRenewableRemainder": {
          "days": 0
        },
        "hadAnySubscription": true,
        "canStartTrial": false,
        "mcdonalds": false
      },
      "subeditor": false,
      "subeditorLevel": 0,
      "pretrialActive": false
    }
  }
}
</pre>
</details>

### Example 1
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.getTokenWithPassword("login", "pass");
        try {
            System.out.println(Account.promocode("promocode", "ru").get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### Example 2
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.setToken("your_token");
        try {
            System.out.println(Account.promocode("promocode", "ru").get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

## Account.settingsChange(org.json.JSONObject data)
**Changes the settings of the account. Send data in json format. Need authorization.**

### Arguments
* **org.json.JSONObject data** - Settings data in json


### Throws
* IOException
* InterruptedException
* ExecutionException
* NoTokenFoundException

### Returns
<details><summary>Class org.json.JSONObject</summary>
<pre>
{
  "invocationInfo": {
    "req-id": "5464576547347834834568",
    "hostname": "music-stable-back-vla-43.vla.yp-c.yandex.net",
    "exec-duration-millis": 23
  },
  "result": {
    "uid": 45334573478,
    "lastFmScrobblingEnabled": ghfhfh,
    "facebookScrobblingEnabled": sdfgsdgsdg,
    "shuffleEnabled": sdfgsdfgsdgsdf,
    "addNewTrackOnPlaylistTop": sdfgsdfer,
    "volumePercents": 80,
    "userMusicVisibility": "dfghsdhsgh",
    "userSocialVisibility": "dfgsdfgsgdf",
    "adsDisabled": true,
    "modified": "fsdhdfhdsfghjsdgh",
    "rbtDisabled": sdfgsdfhgshg,
    "theme": "black",
    "promosDisabled": sdfhshd,
    "autoPlayRadio": sdfgdfsgs,
    "syncQueueEnabled": sdfgdfgs,
    "childModEnabled": sdsdfgsdfg
  }
}
</pre>
</details>

### Example 1
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.getTokenWithPassword("login", "pass");
        try {
            System.out.println(Account.settingsChange("{\"data\":\"data\"").get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### Example 2
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.setToken("your_token");
        try {
            System.out.println(Account.settingsChange("{\"data\":\"data\"").get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

## Account.showSettings()
**Gives you account settings.**

### Throws
* IOException
* InterruptedException
* ExecutionException
* NoTokenFoundException

### Returns
<details><summary>Class org.json.JSONObject</summary>
<pre>
{
  "invocationInfo": {
    "req-id": "56534645453763473473475",
    "hostname": "music-stable-back-vla-19.vla.yp-c.yandex.net",
    "exec-duration-millis": 13
  },
  "result": {
    "uid": 23452346326236,
    "lastFmScrobblingEnabled": true,
    "facebookScrobblingEnabled": sdfgsdfg,
    "shuffleEnabled": sdfgsdgfs,
    "addNewTrackOnPlaylistTop": asda,
    "volumePercents": 2312,
    "userMusicVisibility": "PRIVATE",
    "userSocialVisibility": "23455",
    "adsDisabled": sdag,
    "modified": "3242sdfsd",
    "rbtDisabled": sadfasdf,
    "theme": "default",
    "promosDisabled": asd,
    "autoPlayRadio": truasdfe,
    "syncQueueEnabled": trdfsue,
    "childModEnabled": faadsassdflse
  }
}
</pre>
</details>

### Example 1
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.getTokenWithPassword("login", "pass");
        try {
            System.out.println(Account.showSettings().get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### Example 2
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.setToken("your_token");
        try {
            System.out.println(Account.showSettings().get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

## Account.showInformAccount()
**Gets all information of account.**

### Throws
* IOException
* InterruptedException
* ExecutionException
* NoTokenFoundException

### Returns
<details><summary>Class org.json.JSONObject</summary>
<pre>
{
  "result":{
    "subeditorLevel":0,
    "permissions":{
      "default":[
        "landing-play",
        "feed-play",
        "radio-play",
        "mix-play",
        "play-radio-full-tracks"
    ],
    "values":[
      "landing-play",
      "feed-play",
      "radio-play",
      "mix-play",
      "play-radio-full-tracks"
    ],
    "until":"2022-01-01T00:00:00+00:00"
    },
    "defaultEmail":"example@yandex.ru",
    "subscription":{
      "hadAnySubscription":false,
      "canStartTrial":false,
      "mcdonalds":false
    },
    "subeditor":false,
    "masterhub":{
      "availableSubscriptions":[],
      "activeSubscriptions":[]
    },
    "pretrialActive":false,
    "account":{
      "displayName":"example",
      "fullName":"example example",
      "login":"example",
      "hostedUser":false,
      "serviceAvailable":true,
      "uid":1,
      "firstName":"example",
      "now":"2022-01-01T00:00:00+00:00",
      "nonOwnerFamilyMember":false,
      "region":1,
      "passport-phones":[
        {
          "phone":"+71234567890"
        }
      ],
      "secondName":"example",
      "child":false
    },
    "plus":{
      "isTutorialCompleted":false,
      "hasPlus":false
    },
    "hasOptions":[],
    "userhash":"jkghfkjhgiufghnoushsgkjsdhgkjsd"
  },
  "invocationInfo":{
    "req-id":"1234567890-1234567890",
    "hostname":"music-stable-back-sas-30.sas.yp-c.yandex.net",
    "exec-duration-millis":"72"
  }
}
</pre>
</details>

### Example 1
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.getTokenWithPassword("login", "pass");
        try {
            System.out.println(Account.showInformAccount().get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### Example 2
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.setToken("your_token");
        try {
            System.out.println(Account.showInformAccount().get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

## Account.getLikesTrack()
**"I like" playlist**


### Throws
* IOException
* InterruptedException
* ExecutionException
* NoTokenFoundException

### Returns
<details><summary>Class org.json.JSONObject</summary>
<pre>
{
  "result":{
    "library":{
      "uid":1,
      "playlistUuid":"",
      "tracks":[
        {
          "albumId":"221336",
          "id":"32273030",
          "timestamp":"2022-01-01T01:01:01+00:00"
        }
      ],
      "revision":2
    }
  },
  "invocationInfo":{
    "req-id":"1234567890-1234567890",
    "hostname":"music-stable-back-vla-46.vla.yp-c.yandex.net",
    "exec-duration-millis":"1"
  }
}
</pre>
</details>

### Example 1
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.getTokenWithPassword("login", "pass");
        try {
            System.out.println(Account.getLikesTrack().get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### Example 2
```
import org.ktilis.yandexmusiclib.exeptions.NoTokenFoundException;
import org.ktilis.yandexmusiclib.Account;
import org.ktilis.yandexmusiclib.Token;
import java.io.IOException;
import java.util.concurrent.ExecutionException;

public class Program {
    public static void main(String[] args) {
        Token.setToken("your_token");
        try {
            System.out.println(Account.getLikesTrack().get());
        } catch (IOException | InterruptedException | ExecutionException | NoTokenFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```
