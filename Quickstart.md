First and foremost, versions 0.7.0.1 and up *only* supports OAuth2-based authentication. To get yourself setup with an OAuth2 app, see [here](https://github.com/reddit/reddit/wiki/OAuth2#getting-started).

###Adding the Dependency

JRAW is hosted on Bintray's [jCenter](http://jcenter.bintray.com/net/dean/jraw/JRAW/).

**Gradle**:
```groovy
repositories {
    jcenter()
}

dependencies {
    compile "net.dean.jraw:JRAW:$jrawVersion"
}
```

**Maven**:

Add jCenter (`https://jcenter.bintray.com`) to your repositories and then add the dependency:

```xml
<dependency>
    <groupId>net.dean.jraw</groupId>
    <artifactId>JRAW</artifactId>
    <version>${jraw.version}</version>
</dependency>
```


###Choosing a User-Agent
The first step in using the Reddit API effectively is making sure you're sending a descriptive User-Agent header. This allows Reddit to block buggy versions of your app while not affecting others. An effective User-Agent consists of four parts: The target platform, a unique ID (usually your package), a version, and your Reddit username. Let's say I was creating a script to run on a desktop. My platform would be `desktop`, my unique ID (package) would be `net.dean.awesomebot`, my version would be `0.1`, and my reddit username would be `thatJavaNerd`.

```java
UserAgent myUserAgent = UserAgent.of("desktop", "net.dean.awesomebot", "0.1", "thatJavaNerd");
```

###Authentication

Now we have the minimum amount of data required to create a [`RedditClient`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/RedditClient.html), the most significant class in the library.

```java
RedditClient redditClient = new RedditClient(myUserAgent);
```

Since JRAW works only when using OAuth2, we have to authenticate the `RedditClient`, lest it be rendered useless. Fortunately, `RedditClient` comes with a helper class: [`OAuthHelper`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/oauth/OAuthHelper.html). This guide will assume you picked a script app, since those are the easiest to authenticate. If you need to use a web or installed app, see the [OAuth2 page](https://github.com/thatJavaNerd/JRAW/wiki/OAuth2).

The first thing we need to do is get our credentials in order. JRAW comes with a [`Credentials`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/oauth/Credentials.html) class to help us organize everything.

```java
Credentials credentials = Credentials.script("<username>", "<password>", "<clientId>", "<clientSecret>");
```

To use this data, we need to use the `RedditClient`'s `OAuthHelper`. Since the `Credentials` we created was for a script, we can make use of `OAuthHelper`'s [`easyAuth(Credentials)`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/oauth/OAuthHelper.html#easyAuth(net.dean.jraw.http.oauth.Credentials)) method.

```java
OAuthData authData = redditClient.getOAuthHelper().easyAuth(credentials));
```

Finally, we can notify the `RedditClient` that we have been authorized.

```java
redditClient.authenticate(authData);
```

Now we are fully authorized and are able to make requests to the API successfully! To test it out, try `redditClient.me()`.

Note that you will need to renew your access token after one hour. To do this, see the [OAuth2 page](https://github.com/thatJavaNerd/JRAW/wiki/OAuth2).