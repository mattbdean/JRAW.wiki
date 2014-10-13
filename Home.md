#Introduction
##Design Philosiphy
JRAW was built off the principle that only a few specific classes should be able to access the internet. Therefore, only classes that implement [`NetworkAccessible`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/NetworkAccessible.html) can send HTTP requests. In order for other classes to send HTTP requests, they must acquire a `RestClient`, such as what [`Paginator`](https://github.com/thatJavaNerd/JRAW/blob/master/src/main/java/net/dean/jraw/pagination/Paginator.java) does.

All [models](https://github.com/thatJavaNerd/JRAW/tree/master/src/main/java/net/dean/jraw/models) are instantiated with a Jackson `JsonNode` parsed from responses from the Reddit API.

##Getting Started
See [Quickstart](https://github.com/thatJavaNerd/JRAW/wiki/Quickstart)