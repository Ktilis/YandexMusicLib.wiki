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
