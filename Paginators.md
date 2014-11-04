Iteration through any sort of data returned by the Reddit API is done through the [`Paginator`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/pagination/Paginator.html) class. `Paginator` is used to iterate a `listing`, a data type defined by the Reddit API (*see [here](https://github.com/reddit/reddit/wiki/JSON#listing) for more*). Its respective class can be found [here](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/Listing.html).

Perhaps the most simplistic way to demonstrate a `Paginator` is by using [`SubredditPaginator`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/pagination/SubredditPaginator.html). You can use this class to iterate the submissions on the front page or a subreddit.

```java
RedditClient reddit = new RedditClient("MY-USER-AGENT");
SubredditPaginator frontPage = new SubredditPaginator(reddit);
// Adjust the request parameters
frontPage.setLimit(50);                    // Default is 25 (Paginator.DEFAULT_LIMIT)
frontPage.setTimePeriod(TimePeriod.MONTH); // Default is DAY (Paginator.DEFAULT_TIME_PERIOD)
frontPage.setSorting(Sorting.TOP);         // Default is HOT (Paginator.DEFAULT_SORTING)
// This Paginator is now set up to retrieve the highest-scoring links submitted within the past
// month, 50 at a time

// Since Paginator implements Iterator, you can use it just how you would expect to, using next() and hasNext()
Listing<Submission> submissions = frontPage.next();
for (Submission s : submissions) {
    // Print some basic stats about the posts
    System.out.printf("[/r/%s - %s karma] %s\n", s.getSubredditName(), s.getScore(), s.getTitle());
}
```

The output for this example might look something like this:

```
[/r/pics - 8510 karma] Got divorced, lost my job, so me and my buddy got on our motorcycles and rode North to the Alaskan Arctic until the road ran out.
[/r/funny - 6560 karma] Man trying to return a dog's toy gets tricked into playing fetch
[/r/videos - 6557 karma] Man races train overground from one station to the next.
(...)
```

***

Several `Paginator` subclasses (found in the [`net.dean.jraw.pagination`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/pagination/package-summary.html) package) are provided for you for data that is commonly accessed when writing bots and other applications.

Class                         | Use           | Example Data
----------------------------- | ------------- | :----------:
`AllSubredditsPaginator`      | View the newest or most popular subreddits | [Here](https://www.reddit.com/subreddits/new)
`CompoundSubredditPaginator`  | View submissions from multiple subreddits | [Here](https://www.reddit.com/r/php+badcode)
`InboxPaginator`              | Read a user's inbox | [Here](https://www.reddit.com/message/inbox/)
`LiveThreadPaginator`         | View a live thread's updates (see [here](https://www.reddit.com/live) for more). | [Here](https://www.reddit.com/live/tsjvddf7pftf)
`MultiHubPaginator`           | Designed specifically to iterate /r/multihub and parse the owners and names of multireddits found there | [Here](https://www.reddit.com/r/multihub)
`MultiRedditPaginator`        | Like `SubredditPaginator`, but instead iterates over a multireddit | [Here](https://www.reddit.com/user/music99/m/improvement)
`SearchPaginator`             | Allows access to Reddit's search functionality | [Here](https://www.reddit.com/search)
`SubredditPaginator`          | Iterates over the submissions posted in a subreddit | [Here](https://www.reddit.com/r/programming)
`SpecificPaginator`           | Allows you to iterate over a given set of submission IDs, if for some reason you would like to do that. | [Here](https://www.reddit.com/by_id/t3_92dd8,t3_290287,t3_28zy98,t3_28zh9i)
`UserContributionPaginator`   | Iterates over a user's submissions, comments, gilded comments/submissions, etc. | [Here](https://www.reddit.com/user/spladug/gilded/)
`UserRecordPaginator`        | View listings of users relevant to a specific subreddit (banned, moderators, approved contributors, etc.) | [Here](https://www.reddit.com/r/funny/about/moderators.json)
`UserSubredditsPaginator`     | View the subreddits a user is an approved contributor of, moderates, or is subscribed to | [Here](https://www.reddit.com/subreddits/mine/subscriber)

#Error Handling
Since `Paginator` implements `Iterator` and its method `next()`, all `NetworkException`s thrown by Paginator are encapsulated inside of an `IllegalStateException`.

There are two options available to correctly handle all `NetworkException`s.

1. Use `getListing(true)` instead of `next()`
2. Try/catch IllegalStateExceptions and check if the cause was a NetworkException