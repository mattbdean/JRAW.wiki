##Design Philosophy
JRAW was built off the principle that only a few specific classes should be able to access the network. Therefore, only classes that implement [`NetworkAccessible`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/NetworkAccessible.html) can send HTTP requests. In order for other classes to send HTTP requests, they must acquire a [`RedditClient`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/RedditClient.html), such as what [`Paginator`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/paginators/Paginator.html) does.

All [models](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/package-summary.html) are instantiated with a Jackson `JsonNode` parsed from responses from the Reddit API.

##Getting Started
See [Quickstart](https://github.com/thatJavaNerd/JRAW/wiki/Quickstart)