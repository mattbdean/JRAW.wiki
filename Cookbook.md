# This is for version 0.9.0 and below. The documentation for v1.0.0+ can be found [here](https://mattbdean.gitbooks.io/jraw/cookbook.html)

Here are some of the most basic actions commonly done by Reddit bots. 

#### Login

See the [Quickstart](https://github.com/thatJavaNerd/JRAW/wiki/Quickstart) page.

#### Get my Information

```java
// Assuming your client is authenticated and has requested the 'identity' scope:
LoggedInAccount me = redditClient.me();
```

#### Get the Front Page

Iterating through data provided by the Reddit API is handled by the [`Paginator`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/paginators/Paginator.html) class.

```java
// Set up a Paginator for the front page
SubredditPaginator paginator = new SubredditPaginator(redditClient);
// Request the first page
Listing<Submission> firstPage = paginator.next();

// Iterate over the submissions
for (Submission submission : firstPage) {
    // do something
}
```

You can view more information about Paginators in their [wiki page](https://github.com/thatJavaNerd/JRAW/wiki/Paginators)

#### Traversing a Comment Tree

JRAW provides a [`CommentNode`](https://thatjavanerd.github.io/JRAW/docs/0.7.0.1/net/dean/jraw/models/CommentNode.html) class specifically designed to make traversing a comment tree simple.

```java
CommentNode rootNode = submission.getComments();
// By default, this Iterable will use pre-order traversal.
// By passing a TraversalMethod in the walkTree() method,
// you can change the way in which the comments will be iterated.
Iterable<CommentNode> iterable = rootNode.walkTree();

for (CommentNode node : iterable) {
    // do something
}
```


#### Checking a Method's OAuth2 scope

If a method is annotated with [`EndpointImplementation`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/EndpointImplementation.html), then that method will send a request to the Reddit API when called. To check the scope of an endpoint, one may find the annotation's value in the [`Endpoints`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/Endpoints.html) class and it will tell you what the required scope is.

For example, let's say we want to find out what the scope is for [`RedditClient.getSubmission()`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/RedditClient.html#getSubmission(net.dean.jraw.http.SubmissionRequest)) is. All we have to do is see that that the value of the method's `EndpointImplementation` is [`Endpoints.COMMENTS_ARTICLE`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/Endpoints.html#COMMENTS_ARTICLE). From there, it says:

>Represents the endpoint `GET /comments/{article}` included in the "read" scope.

So now we know that to use this method without error, we need to request the "read" scope.