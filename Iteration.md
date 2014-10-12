Iteration through any sort of data returned by the Reddit API is done through the [`Paginator`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/pagination/Paginator.html) class. `Paginator` is used to iterate a listing, a data type defined by the Reddit API (*see [here](https://github.com/reddit/reddit/wiki/JSON#listing) for more*).

Several `Paginator` subclasses (found in the [`net.dean.jraw.pagination`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/pagination/package-summary.html) package) are provided for you for easy access to common data.

Class                     | Use           | Example
------------------------- | ------------- | -------
`AllSubredditsPaginator`  | View the newest or most popular subreddits | [Here](https://www.reddit.com/subreddits/popular)
`CompountSubredditPaginator`  | View submissions from multiple subreddits | [Here](https://www.reddit.com/r/php+badcode)
`MultiHubPaginator`  | Designed specifically to iterate /r/multihub and parse the owner and name of a multireddit | [Here](https://www.reddit.com/r/multihub)
`Paginator`  |  | [Here]()
`Paginator`  |  | [Here]()
`Paginator`  |  | [Here]()
`Paginator`  |  | [Here]()