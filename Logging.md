###General Logging
JRAW uses SLF4J as its logging framework. The project-wide logger can be obtained using [`JrawUtils.logger()`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/JrawUtils.html#logger()).

###Logging HTTP Activity
All `RestClient`s have access to an instance of [`HttpLogger`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/HttpLogger.html). This `HttpLogger` allows for the logging of HTTP requests and responses, more specifically, `RestRequest`s and `RestResponse`s.