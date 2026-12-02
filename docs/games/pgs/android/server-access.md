---
title: https://developer.android.com/games/pgs/android/server-access
url: https://developer.android.com/games/pgs/android/server-access
source: md.txt
---

> Documentation index: https://developer.android.com/games/llms.txt

We recommend that you use [GamesSignInClient](https://developers.google.com/android/reference/com/google/android/gms/games/GamesSignInClient)
to authenticate players and securely pass the player's identity to the backend
server. This enables your game to securely retrieve the player's identity and
other data without being exposed to potential tampering while passing through
the device.

Once the player authenticates successfully, you can request a special single-use
code (called the *server auth code*) from the Play Games Services v2 SDK, which
the client passes to the server. Then, on the server, exchange the server auth
code for an OAuth 2.0 token that the server can use to make calls to the
Google Play Games Services API.

For additional guidance on adding authentication in your games, see
[Platform authentication for Android Games](https://developer.android.com/games/pgs/android/android-signin.md.txt).

The following steps are required for offline access:

1. In the Google Play Console: Create a credential for your game server. The OAuth client type of the credential will be "web".
2. In the Android app: As part of platform authentication, request a server auth code for your server's credential, and pass that to your server. The `GamesSignInClient` can request three OAuth 2.0 scopes when requesting server-side access to Play Games Services web APIs. The optional scopes are `EMAIL`, `PROFILE`, and `OPEN_ID`. The two default scopes are `DRIVE_APPFOLDER` and `GAMES_LITE`.
3. On your game server: Exchange the server auth code for an OAuth access token using Google auth services, and then use this to call the Play Games Services [REST APIs](https://developer.android.com/games/services/web/api/rest.md.txt).

## Before you begin

You'll first need to add your game in the
[Google Play Console](https://play.google.com/apps/publish/), as described in
[Set Up Google Play Games Services](https://developer.android.com/games/pgs/console/setup.md.txt), and
integrate [Play Games Services platform authentication](https://developer.android.com/games/pgs/platform-authentication.md.txt) with your game.

## Create a server-side web app

Google Play Game services does not provide backend
support for Web games. However, it does provide backend server support
for your Android game's server.

If you want to use the
[REST APIs for Google Play Games services](https://developer.android.com/games/services/web/api/rest.md.txt)
in your server-side app, follow these steps:

1. In the [Google Play Console](https://google.play/business/), select a game.
2. Go to **Play Games Services \> Setup and management \> Configuration**.
3. Select *Add credential* to be brought to the *Add credential page* . Select *Game server* as the credential type and continue onto the *Authorization* section.
   1. If your game server already has an OAuth client ID select it from the drop down menu. After saving your changes, move onto [the next section](https://developer.android.com/games/pgs/android/server-access.md.txt#get-auth-code).
   2. If you don't have an existing OAuth client ID for your game server, you can create one.
      1. Click *Create OAuth client* and follow the *Create OAuth Client ID* link.
      2. This will bring you to the Google Cloud Platform's *Create OAuth Client ID* page for your project associated with your game.
      3. Fill out the page's form and click create. Be sure to set the Application type to Web application.
      4. Return to the *Add credential page's Authorization* section, select the newly created OAuth client and save your changes.

## Get the server auth code

To retrieve a server auth code that your game can use for access tokens on your
backend server:

1. Call `requestServerSideAccess` from the client.
   1. Be sure that you use the **OAuth Client ID registered for your game
      server** and not the OAuth Client ID of your Android application.
   2. (Optional) If your game server requires offline access (long lived access using a refresh token) to Play Games Services, you can set the `forceRefreshToken` parameter to true.
2. (Optional) As part of the authentication, new users should encounter a
   single consent screen for additional scopes.
   Upon accepting the consent, you set the `scopes` parameter with
   `EMAIL`, `PROFILE`, and `OPEN_ID` OAuth scopes. If users decline the
   consent, only the two default scopes `DRIVE_APPFOLDER` and `GAMES_LITE` are
   sent to the backend.

   <br />

   [![Consent screen for additional OAuth scopes.](https://developer.android.com/static/images/games/pgs/scopeid.png)](https://developer.android.com/static/images/games/pgs/scopeid.png) Consent screen for additional OAuth scopes. (click to enlarge).

   <br />


   ```java
    GamesSignInClient gamesSignInClient = PlayGames.getGamesSignInClient(this);
    gamesSignInClient.requestServerSideAccess(OAUTH_2_WEB_CLIENT_ID, /* forceRefreshToken= / false,
        / Additional AuthScope */ scopes)
      .addOnCompleteListener( task -> {
        if (task.isSuccessful()) {
          AuthResponse authresp = task.getResult();
          // Send the authorization code as a string and a
          // list of the granted AuthScopes that were granted by the
          // user. Exchange for an access token.
          // Verify the player with Play Games Services REST APIs.
        } else {
          // Failed to retrieve authentication code.
        }
    });
    
   ```

   <br />

3. Send the OAuth auth code token to your backend server so it may be exchanged,
   the Player ID verified against the Play Games Services REST APIs, and then
   authenticated with your game.

## Send the server auth code

Send the server auth code to your backend server to exchange for access and
refresh tokens. Use the access token to call the Play Games Services API on
behalf of the player and, optionally, store the refresh token to acquire a new
access token when the access token expires.

For more information about how Player IDs work, see [Next-generation Player IDs](https://developer.android.com/games/pgs/next-gen-player-ids.md.txt).

The following code snippet shows how you might implement the server-side code in
the Java programming language to exchange the server auth code for access
tokens.

### Java

```java
/**
 * Exchanges the authcode for an access token credential. The credential
 * is associated with the given player.
 *
 * @param authCode - the non-null authcode passed from the client.
 * @param player   - the player object which the given authcode is
 *                 associated with.
 * @return the HTTP response code indicating the outcome of the exchange.
 */
private int exchangeAuthCode(String authCode, Player player) {
try {

    // The client_secret.json file is downloaded from the Google API
    // console. This is used to identify your web application. The
    // contents of this file shouldn't be shared.

    File secretFile = new File("client_secret.json");

    // If we don't have the file, we can't access any APIs, so return
    // an error.
    if (!secretFile.exists()) {
        log("Secret file : " + secretFile
                .getAbsolutePath() + "  does not exist!");
        return HttpServletResponse.SC_FORBIDDEN;
    }

    GoogleClientSecrets clientSecrets = GoogleClientSecrets.load(
            JacksonFactory.getDefaultInstance(), new
            FileReader(secretFile));

    // Extract the application id of the game from the client id.
    String applicationId = extractApplicationId(clientSecrets
            .getDetails().getClientId());

    GoogleTokenResponse tokenResponse =
            new GoogleAuthorizationCodeTokenRequest(
            HTTPTransport,
            JacksonFactory.getDefaultInstance(),
            "https://oauth2.googleapis.com/token",
            clientSecrets.getDetails().getClientId(),
            clientSecrets.getDetails().getClientSecret(),
            authCode,
            "")
            .execute();

    TokenVerifier(tokenResponse);

    log("hasRefresh == " + (tokenResponse.getRefreshToken() != null));
    log("Exchanging authCode: " + authCode + " for token");
    Credential credential = new Credential
            .Builder(BearerToken.authorizationHeaderAccessMethod())
            .setJsonFactory(JacksonFactory.getDefaultInstance())
            .setTransport(HTTPTransport)
            .setTokenServerEncodedUrl("https://www.googleapis.com/oauth2/v4/token")
            .setClientAuthentication(new HttpExecuteInterceptor() {
                @Override
                public void intercept(HttpRequest request)
                        throws IOException {
                        }
            })
            .build()
            .setFromTokenResponse(tokenResponse);

    player.setCredential(credential);

    // Now that we have a credential, we can access the Games API.
    PlayGamesAPI api = new PlayGamesAPI(player, applicationId,
            HTTPTransport, JacksonFactory.getDefaultInstance());

    // Call the verify method, which checks that the access token has
    // access to the Games API, and that the Player ID used by the
    // client matches the playerId associated with the accessToken.
    boolean ok = api.verifyPlayer();

    // Call a Games API on the server.
    if (ok) {
        ok = api.updatePlayerInfo();
        if (ok) {
            // persist the player.
            savePlayer(api.getPlayer());
        }
    }

    return ok ? HttpServletResponse.SC_OK :
            HttpServletResponse.SC_INTERNAL_SERVER_ERROR;

  } catch (IOException | GeneralSecurityException e) {
    e.printStackTrace();
  }
  return HttpServletResponse.SC_INTERNAL_SERVER_ERROR;
}
```

You can retrieve the OAuth scopes using the
[Google API Client Libraries](https://developers.google.com/api-client-library)
in Java or Python to get the `GoogleIdTokenVerifier` object. The following code
snippet shows the implementation in Java programming language.

### Java

```java
import com.google.api.client.googleapis.auth.oauth2.GoogleIdToken;
import com.google.api.client.googleapis.auth.oauth2.GoogleIdToken.Payload;
import com.google.api.client.googleapis.auth.oauth2.GoogleIdTokenVerifier;
import com.google.api.client.googleapis.auth.oauth2.GoogleTokenResponse;
import com.google.api.client.googleapis.javanet.GoogleNetHttpTransport;
import com.google.api.client.http.HttpTransport;
import com.google.api.client.json.gson.GsonFactory;
import java.io.IOException;
import java.security.GeneralSecurityException;
import java.util.Collections;

// Initialize a single shared, thread-safe HttpTransport and
// GoogleIdTokenVerifier once so Google's public keys are cached across calls.
private static final GoogleIdTokenVerifier VERIFIER = createVerifier();

private static GoogleIdTokenVerifier createVerifier() {
    try {
        HttpTransport transport = GoogleNetHttpTransport.newTrustedTransport();
        return new GoogleIdTokenVerifier.Builder(
                transport, GsonFactory.getDefaultInstance())
            // Specify the WEB_CLIENT_ID of the app that accesses the backend:
            .setAudience(Collections.singletonList(WEB_CLIENT_ID))
            // Or, if multiple clients access the backend:
            //.setAudience(Arrays.asList(WEB_CLIENT_ID_1, WEB_CLIENT_ID_2, WEB_CLIENT_ID_3))
            .build();
    } catch (GeneralSecurityException | IOException e) {
        throw new IllegalStateException(
            "Failed to initialize GoogleIdTokenVerifier", e);
    }
}

/**
 * Verifies the ID token and extracts additional OAuth scopes.
 * If additional OAuth scopes are not requested, the idToken will be null.
 *
 * @param tokenResponse - the tokenResponse passed from the exchangeAuthCode
 *                        function.
 *
 **/

void TokenVerifier(GoogleTokenResponse tokenResponse)
    throws GeneralSecurityException, IOException {

    String idTokenString = tokenResponse.getIdToken();
    if (idTokenString == null) {
        // Additional OAuth scopes were not requested.
        return;
    }

    GoogleIdToken idToken = VERIFIER.verify(idTokenString);

    if (idToken != null) {
        Payload payload = idToken.getPayload();

    // Print user identifier
    String userId = payload.getSubject();
    System.out.println("User ID: " + userId);

    // Get profile information from payload
    String email = payload.getEmail();
    boolean emailVerified = Boolean.valueOf(payload.getEmailVerified());
    String name = (String) payload.get("name");
    String pictureUrl = (String) payload.get("picture");
    String locale = (String) payload.get("locale");
    String familyName = (String) payload.get("family_name");
    String givenName = (String) payload.get("given_name");

    // This ID is unique to each Google Account, making it suitable for use as
    // a primary key during account lookup. Email is not a good choice because
    // it can be changed by the user.
    String sub = payload.getSubject();

    // Use or store profile information
    // ...

    } else {
      System.out.println("Invalid ID token.");
    }
}
```

## Call REST APIs from the server

See [REST APIs for Google Play Games services](https://developer.android.com/games/services/web/api/rest.md.txt)
for a full description of API calls available.

Examples of REST API calls that you might find useful include the following:

### Player

To get the authenticated player's ID and profile data, call [Players.get](https://developer.android.com/games/services/web/api/rest/v1/players/get.md.txt)
with `'me'` as the ID.

### Friends

See the [Friends](https://developer.android.com/games/pgs/friends.md.txt) guide for details.

- To retrieve the player's list of friends, call
  [Players.list](https://developer.android.com/games/services/web/api/rest/v1/players/list.md.txt)
  with `friends_all` as the `collection`.

- To verify whether you have access to a friends list, call
  [Players.get](https://developer.android.com/games/services/web/api/rest/v1/players/get.md.txt)
  with `me` as the `playerID`, and
  view the
  [`profileSettings.friendsListVisibility`](https://developer.android.com/games/services/web/api/rest/v1/players.md.txt#Player.FriendsListVisibility)
  field in the response.

### Achievements

See the [Achievements](https://developer.android.com/games/pgs/achievements.md.txt) guide for details.

- To get a list of current achievements, call
  [AchievementDefinitions.list](https://developer.android.com/games/services/web/api/rest/v1/achievementDefinitions/list.md.txt).

- Combine that with a call to
  [Achievements.list](https://developer.android.com/games/services/web/api/rest/v1/achievements/list.md.txt)
  to find out which ones the player unlocked.

- Call
  [Achievements.unlock](https://developer.android.com/games/services/web/api/rest/v1/achievements/unlock.md.txt)
  to unlock a player achievement.

- Call
  [Achievements.increment](https://developer.android.com/games/services/web/api/rest/v1/achievements/increment.md.txt)
  to report progress on an achievement, and find out if the player unlocked it.

- If you are debugging a game that hasn't reached production, you can call
  [Achievements.reset](https://developer.android.com/games/services/management/api/achievements/reset.md.txt)
  or
  [Achievements.resetAll](https://developer.android.com/games/services/management/api/achievements/resetAll.md.txt)
  from the Management APIs to reset achievements to their original state.

### Leaderboards

See the [Leaderboards](https://developer.android.com/games/pgs/leaderboards.md.txt) guide for details.

- To get a list of all scoreboards in the game, call
  [Leaderboards.list](https://developer.android.com/games/services/web/api/rest/v1/leaderboards/list.md.txt).

- If a player is done with a game, you can submit their score to
  [Scores.submit](https://developer.android.com/games/services/web/api/rest/v1/scores/submit.md.txt)
  and find out if it is a new high score.

- To display a leaderboard, get the data from
  [Scores.list](https://developer.android.com/games/services/web/api/rest/v1/scores/list.md.txt)
  and show it to the user.

- Use [Scores.listWindow](https://developer.android.com/games/services/web/api/rest/v1/scores/listWindow.md.txt)
  to find an assortment of scores close to the user's high score.

- To get more information about the player's score in a particular leaderboard
  (for example, if the player is in the top 12% of all players), call
  [Scores.get](https://developer.android.com/games/services/web/api/rest/v1/scores/get.md.txt).

- If you are debugging a game, you can call
  [Scores.reset](https://developer.android.com/games/services/management/api/scores/reset.md.txt)
  from the Management APIs to reset all scores for that player from a particular
  leaderboard.