The [`:endpoints`](https://github.com/thatJavaNerd/JRAW/tree/master/endpoints) subproject is responsible for generating files based on URIs found in [`endpoints.json`](https://github.com/thatJavaNerd/JRAW/blob/master/endpoints/src/main/resources/endpoints.json) and methods annotated with the [`@EndpointImplementation`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/EndpointImplementation.html) annotation.

###AbstractEndpointGenerator
This class provides a template for a class that generates or modifies a file based off of the information that `EndpointAnalyzer` provides.

###EndpointAnalyzer
This class hosts the subproject's main method, which takes three arguments. Each of these arguments corresponds to a separate `AbstractEndpointGenerator`. To invoke this class using Gradle, run `./gradlew endpoints:update`.

##Generators
| Name               | Purpose |
| ------------------ | ------- |
| `JavaGenerator`    | Generates [`Endpoints.java`](https://github.com/thatJavaNerd/JRAW/blob/master/build/generated-src/net/dean/jraw/Endpoints.java) |
| `MarkdownGenerator`| Generates [`ENDPOINTS.md`](https://github.com/thatJavaNerd/JRAW/blob/master/ENDPOINTS.md). |
| `ReadmeGenerator`  | Updates the "api-coverage" badge in [`README.md`](https://github.com/thatJavaNerd/JRAW/blob/master/README.md) |