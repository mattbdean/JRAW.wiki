To do anything major with JRAW, you will have to use the [`RedditClient`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/RedditClient.html) class:

```java
RedditClient reddit = new RedditClient("MY-USER-AGENT");
```

If you want to anything that involves an authenticated user, you will have to login:

```java
LoggedInAccount account = reddit.login("MY-USERNAME", "MY-PASSWORD");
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
account.submitContent(new LoggedInAccount.SubmissionBuilder(url, SUBREDDIT, TITLE));

// Self-post
String content = // ...
account.submitContent(new LoggedInAccount.SubmissionBuilder(content, SUBREDDIT, TITLE));

// Do stuff with a submission
Submission submission = reddit.getSubmission("28d6vv"); // http://redd.it/28d6vv
me.vote(submission, VoteDirection.UPVOTE);
me.setSaved(submission, true);
me.setHidden(submission, true);
```

The best way to learn how to use a library is by looking at its [unit tests](https://github.com/thatJavaNerd/JRAW/tree/master/src/test/java/net/dean/jraw/test). These tests cover most every part of the library.