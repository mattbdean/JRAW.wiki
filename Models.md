##Hierarchy
[`JsonModel`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/JsonModel.html) is the superclass for all models in JRAW, including [`Thing`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/Thing.html). All "core" models (ones defined by the [Reddit wiki on GitHub](https://github.com/reddit/reddit/wiki/JSON)) extend `Thing` except for `Listing`, which extends `Thing`'s superclass, `RedditObject`

An overview of the models looks like this:

![UML](https://raw.githubusercontent.com/thatJavaNerd/JRAW/master/uml/UML.png)

##Data Retrieval

The workings behind getter methods of models are not the same as most Java objects. All models are instantiated with a [Jackson](http://jackson.codehaus.org/) JsonNode. Each getter method retrieves a value from the "data" node (*see [here](http://www.reddit.com/user/way_fairer/about.json) for an example*) by using a key specific to that method.