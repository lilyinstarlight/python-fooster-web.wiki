### Multiple Headers with Same Field Name
###### RFC 2616 4.2

The server will accept multiple headers with the same field name, however, they will not be combined but rather overwritten in the order they are received.

### HTTP Method Case
###### RFC 2616 5.1.1

The methods on the server are case-independent and so using `get` instead of `GET` will have the same outcome.

### Host Header Field
###### RFC 2616 14.23

The server ignores the `Host` header field and so does not respond with a `400` error if it is not present.