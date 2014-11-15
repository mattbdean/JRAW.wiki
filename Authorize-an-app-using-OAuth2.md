>Note: These features will become available upon release of v0.6.0

If the app type is script, one can simply do the following: 

```java
RedditOAuth2Client reddit = new RedditOAuth2Client("MY-USER-AGENT");
LoggedInAccount me = reddit.login(Credentials.script(...));
```

For 'web' and 'installed' app types, the process is a bit more complex. A general outline is as follows:

```java
RedditOAuth2Client reddit = new RedditOAuth2Client("MY-USER-AGENT");
OAuthHelper authHelper = reddit.getOAuthHelper();

String appRedirectUri = // your app's redirect URI. Must match exactly.
Credentials credentials = // Credentials.webapp(...) or Credentials.installedApp(...)
String promptUrl = authHelper.getAuthorizationUrl(credentials.getClientId(), appRedirectUri,
        /* able to refresh access token? */, "scope1", "scope2", "scope3");

// Send the user to promptUrl now

String redirectUrl = // capture the final URL after the user accepts or denies access

// Retrieve the access token
AuthData data = authHelper.onUserChallenge(redirectUrl, redirect, credentials);
// Notify the client that we have been authorized
LoggedInAccount me = reddit.onAuthorized(data, credentials);
```