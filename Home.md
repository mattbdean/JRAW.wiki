##Design Philosophy

JRAW is designed with simplicity in mind; each class operates on a "need-to-know" basis. Therefore, only specific classes can execute a network request, facilitate the transfer of data, etc. The library is divided into four sections: networking, authentication, management, models, and pagination.

####Networking

Defined in `net.dean.jraw.http`

Throughout the library, only classes that implement [`NetworkAccessible`](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/http/NetworkAccessible.html) can send HTTP requests.

####Authentication

Defined in `net.dean.jraw.auth`

####Management

Defined in `net.dean.jraw.managers`

####Models

Defined in `net.dean.jraw.models`

All [models](https://thatjavanerd.github.io/JRAW/docs/latest/net/dean/jraw/models/package-summary.html) are instantiated with a Jackson `JsonNode` parsed from responses from the reddit API.

####Pagination

Defined in `net.dean.jraw.paginators`

##Getting Started
See [Quickstart](https://github.com/thatJavaNerd/JRAW/wiki/Quickstart)