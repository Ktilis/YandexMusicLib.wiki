**This method shows whether your account is involved in Yandex experiments. Authorization is required.**

## Throws
* IOException
* InterruptedException
* ExecutionException
* NoTokenFoundException

## Return
<details><summary>Class org.json.JSONObject</summary>
<pre>
{"invocationInfo":{"hostname":"music-stable-back-vla-55.vla.yp-c.yandex.net","req-id":"8452358923523523572-03492849284923423948","exec-duration-millis":"5"},"result":{" iOSShareStickerNew":"on"," webAutoPaywall ":"default","2022":"default","3dsRubilnik":"default","100":"default","AA_UseDeviceId":"default","ABTestIds":"","AddMissingTempCachedIdToHistory":"default","AdnroidNezabudni":"default","AndroidAppThemeAsyncLoader_Dev":"default","AndroidArtistsPlaylists":"on","AndroidAudioFocusRequesterRefactorExperiment_Dev":"default","AndroidAudioOutputLogs":"default","AndroidAudiobooksSection":"on","AndroidAutoLikeFix_Dev":"on","AndroidChartTrackCell":"on","AndroidCollectionEpisodes":"on","AndroidContentBlinkingFixToggle_Dev":"default","AndroidContextSearch":"on","AndroidDoNotPauseYoutubeExperiment_Dev":"default","AndroidFamilyAlert":"default","AndroidFamilyPlus":"default" A lot of text

</pre>
</details>

## Example 1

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

## Example 2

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
