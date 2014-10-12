To do anything major with JRAW, you will have to use the [`RedditClient`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/RedditClient.html) class:

```java
RedditClient reddit = new RedditClient("MY-USER-AGENT");
```

If you want to anything that involves an authenticated user, you will have to login:

```java
LoggedInAccount account = reddit.login("MY-USERNAME", "MY-PASSWORD");
```

>Note: If you have [enabled site-wide HTTPS](https://www.reddit.com/prefs/security), then `RedditClient` will send HTTPS requests by default. To change this, use `reddit.setHttpsDefault(boolean)`.

See [`RedditClient`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/RedditClient.html) and [`LoggedInAccount`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/LoggedInAccount.html) for all the cool things you can do now.