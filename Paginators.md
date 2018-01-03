# This is for version 0.9.0 and below. The documentation for v1.0.0+ can be found [here](https://mattbdean.gitbooks.io/jraw/pagination.html)

Iteration through any sort of data returned by the Reddit API is done through the [`Paginator`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/paginators/Paginator.html) class. `Paginator` is used to iterate a `listing`, a data type defined by the Reddit API (see [here](https://github.com/reddit/reddit/wiki/JSON#listing) for more). Its respective class can be found [here](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/Listing.html).

Perhaps the most simplistic way to demonstrate a `Paginator` is by using [`SubredditPaginator`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/paginators/SubredditPaginator.html). You can use this class to iterate the submissions on the front page or a subreddit.

```java
RedditClient reddit = new RedditClient(UserAgent.of(...)));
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

`Paginator` and its subclasses can found in the [`net.dean.jraw.paginators`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/paginators/package-summary.html) package.