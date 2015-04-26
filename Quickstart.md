### Dependency Resolution

Before working with JRAW, you need to get familiar with using either [Gradle](https://gradle.org/getting-started-jvm/) or [Apache Maven](https://maven.apache.org/what-is-maven.html) for your Java project. Installation guides are here:

* [Gradle](https://gradle.org/getting-started-jvm/)
  * [Creating a Gradle Project](https://gradle.org/docs/current/userguide/tutorial_java_projects.html)
* [Apache Maven](https://maven.apache.org/what-is-maven.html) 
  * [Installing Maven for Eclipse](http://stackoverflow.com/questions/8620127/maven-in-eclipse-step-by-step-installation/13640110#13640110)
  * [Maven Command Line](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) - First, install Maven via software repositories, such as `apt-get install maven`. Then you can use it to build via command line.

### Adding the Dependency

JRAW is hosted on Bintray's [jCenter](http://jcenter.bintray.com/net/dean/jraw/JRAW/).

**Gradle**:
```groovy
repositories {
    jcenter()
}

// using 0.7.0.2 for this example
dependencies {
    compile "net.dean.jraw:JRAW:0.7.0.2"
}
```

Make sure to replace `0.7.0.2` with the JRAW version that you need.

**Maven**:

Add jCenter (`https://jcenter.bintray.com`) to your repositories and then add the dependency to the `pom.xml`:

```xml
<dependency>
    <groupId>net.dean.jraw</groupId>
    <artifactId>JRAW</artifactId>
    <version>${jraw.version}</version>
</dependency>
```


###Choosing a User-Agent
The first step in using the Reddit API effectively is making sure you're sending a descriptive User-Agent header. This allows Reddit to block buggy versions of your app while not affecting others. An effective User-Agent consists of four parts: The target platform, a unique ID (usually your package), a version, and a Reddit username. Say, for example, someone was creating an app called "Awesome App." Their platform would be `android`, their unique ID (package) could be `com.example.awesomeapp`, and their version could be something like `0.1`. For the sake of example, let's say their username is `thatJavaNerd`.

```java
UserAgent myUserAgent = UserAgent.of("desktop", "net.dean.awesomebot", "0.1", "thatJavaNerd");
```

###Authentication

Now we have the minimum amount of data required to create a [`RedditClient`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/RedditClient.html):

```java
RedditClient redditClient = new RedditClient(myUserAgent);
```

Since JRAW only supports OAuth2, we have to authenticate the `RedditClient` before we can get any useful responses from the API. Fortunately, `RedditClient` comes with a helper class: [`OAuthHelper`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/oauth/OAuthHelper.html). This guide will assume you picked a script app, since those are the easiest to authenticate. If you need to use a web or installed app, see the [OAuth2 page](https://github.com/thatJavaNerd/JRAW/wiki/OAuth2).

The first thing we need to do is get our credentials in order. JRAW comes with a [`Credentials`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/oauth/Credentials.html) class to help us organize everything.

```java
Credentials credentials = Credentials.script("<username>", "<password>", "<clientId>", "<clientSecret>");
```

To use this data, we need to use the `RedditClient`'s `OAuthHelper`. Since the `Credentials` we created was for a script, we can make use of `OAuthHelper`'s [`easyAuth(Credentials)`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/oauth/OAuthHelper.html#easyAuth(net.dean.jraw.http.oauth.Credentials)) method.

```java
OAuthData authData = redditClient.getOAuthHelper().easyAuth(credentials);
```

Finally, we can notify the `RedditClient` that we have been authorized.

```java
redditClient.authenticate(authData);
```

Now we are fully authorized and are able to make requests to the API successfully! To test it out, try `redditClient.me()`.

Note that you will need to renew your access token after one hour. To do this, see the [OAuth2 page](https://github.com/thatJavaNerd/JRAW/wiki/OAuth2).