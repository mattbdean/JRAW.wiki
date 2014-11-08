To do anything of value with JRAW, you will have to obtain an instance of the [`RedditClient`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/RedditClient.html) class:

```java
RedditClient reddit = new RedditClient("MY-USER-AGENT");
```

Basic site features such as voting and commenting are provided by [`AccountManager`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/managers/AccountManager.html)

```java
LoggedInAccount account = reddit.login(Credentials.standard("MY-USERNAME", "MY-PASSWORD"));
AccountManager manager = new AccountManager(reddit);

manager.submitContent(...)
manager.reply(...)
manager.vote(...)
```

>Note: If you have [enabled site-wide HTTPS](https://www.reddit.com/prefs/security), then `RedditClient` will send HTTPS requests by default. To change this, use `reddit.setHttpsDefault(boolean)`.

##Examples
**Iterate through the front page**

```java
SubredditPaginator frontPage = new SubredditPaginator(reddit); // Second parameter could be a subreddit
while (frontPage.hasNext()) {
    Listing<Submission> submissions = frontPage.next();

    for (Submission submission : submissions) {
        System.out.println(submission.getTitle());
    }
}
```
>See [here](https://github.com/thatJavaNerd/JRAW/wiki/Paginators) for more information on Paginators.

**Post a link**
```java
// Link
URL url = // ...
manager.submitContent(new AccountManager.SubmissionBuilder(url, SUBREDDIT, TITLE));

// Self-post
String content = // ...
manager.submitContent(new AccountManager.SubmissionBuilder(content, SUBREDDIT, TITLE));

// Do stuff with a submission
Submission submission = reddit.getSubmission("28d6vv"); // http://redd.it/28d6vv
manager.vote(submission, VoteDirection.UPVOTE);
manager.setSaved(submission, true);
manager.setHidden(submission, true);
```

The best way to learn how to use a library is by looking at its [unit tests](https://github.com/thatJavaNerd/JRAW/tree/master/src/test/java/net/dean/jraw/test). These tests cover most every part of the library.