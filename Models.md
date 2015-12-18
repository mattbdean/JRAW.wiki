##Hierarchy
[`JsonModel`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/JsonModel.html) is the superclass for all models in JRAW, including [`Thing`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/Thing.html). Most models will extend either `Thing` or its superclass, [`RedditObject`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/RedditObject.html).

<table class="image">
<caption align="bottom"><em>Last updated for v0.6.0</em></caption>
<tr><td><img src="https://raw.githubusercontent.com/thatJavaNerd/JRAW/master/_assets/UML.png" alt="UML diagram for the models in v0.6.0"/></td></tr>
</table>

##Data Retrieval

The workings behind getter methods of models are not the same as most Java objects. All models are instantiated with a [Jackson](http://jackson.codehaus.org/) JsonNode. Each getter method retrieves a value from the "data" node (*see [here](http://www.reddit.com/user/way_fairer/about.json) for an example*) by using a key specific to that method.