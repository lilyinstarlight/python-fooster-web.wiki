Getting Started
===============

The basic goal of fooster-web is to associate routes with handlers. Routes are regular expressions that match HTTP resources and handlers are Python objects that implement HTTP methods for these routes.


Routes
------

Routes are standard Python regular expressions that are matched against HTTP resources. The expressions are automatically understood to be the complete resource and so do not do partial matches. This means that the route `r'/world'` will not match the resource `/hello/world`. An example route could be `r'/(?P<path>.*)'` which will match any resource beginning with `/`, such as `/hello` or `/world`. It will additionally store the part after the '/' in a group that can be retrieved from the associated handler.


Handlers
--------

Handlers are Python objects that implement HTTP methods by `do_*` member methods. The methods return a status code and content that can be one of string, bytes, or I/O. Access to captured regular expression groups is available via the `groups` member variable. Additionally, request and response information can be read and set via member variables. For example, a handler could implement `do_get` and `do_put` methods to a resource that can retrieve and change a resource via the `GET` and `PUT` HTTP methods.


Example: Hello World
--------------------

```python
import fooster.web

class Handler(fooster.web.HTTPHandler):
	def do_get(self):
		return 200, 'Hello World!'

routes = { r'/': Handler }

httpd = fooster.web.HTTPServer(('localhost', 8000), routes)
httpd.start()
```

The above example will start a web server which when a request is made to `/`, will return a 200 status code and 'Hello World!'. First, a `Handler` class is created that inherits from the `fooster.web.HTTPHandler` class and implements the `do_get` method. Next, the resource `/` is associated with `Handler`. Finally a server is constructed to listen on host 'localhost' and port 8000 with the given routes and the server is started.


Errors
------

An instance of `fooster.web.HTTPError` can be raised at any time and it will be handled and cleaned up. For example, if a route such as `r'/(?P<path>.*)'` is backed by a database but the request resource `/hello` is not present, then `fooster.web.HTTPError(404)` should be raised to indicate this. Errors can also optionally contain a message to send to the client such as in `fooster.web.HTTPError(400, 'Requests to "/hello" require the "World" header.')`.


Request
-------

For each request to the server, a `fooster.web.HTTPRequest` is created which handles parsing and storing request data. Within an instance of the `fooster.web.HTTPHandler` object, it is available via the `request` member variable. Notable member variables that the `fooster.web.HTTPRequest` objects contains are the original HTTP method (`method`), the resource (`resource`), the headers (`headers`), the request body (`body`), and whether the connection should be kept alive (`keepalive`). The `keepalive` member can be changed to indicate to the client that another request should not be made in this connection and indicates to the server to clean-up the connection.


### Important

Note that because fooster-web is process-pooled, each instance of `fooster.web.HTTPRequest` is instantiated and run in a different process and therefore applications must use either some kind of concurrent database or message passing for sharing state (primitives for message passing as well as implementations of state sharing on top of it are available in Python's `multiprocessing` module). If `multiprocessing.Manager` is used, it should be passed to the HTTP server to prevent it from creating its own multiprocessing manager.


Example: Simple Key-Value Data Store
------------------------------------

```python
import multiprocessing

import fooster.web


sync = multiprocessing.Manager()
saved = sync.dict()


class Handler(fooster.web.HTTPHandler):
	def do_get(self):
		try:
			return 200, saved[self.groups['path']]
		except KeyError:
			raise fooster.web.HTTPError(404)

	def do_put(self):
		saved[self.groups['path']] = self.request.body

		return 200, 'Accepted'

	def do_delete(self):
		try:
			del saved[self.groups['path']]
		except KeyError:
			raise fooster.web.HTTPError(404)

		return 200, 'Deleted'


routes = { r'/(?P<path>.*)': Handler }

httpd = fooster.web.HTTPServer(('localhost', 8000), routes, sync=sync)
httpd.start()

httpd.join()
```

The above example demonstrates regular expression grouping, multiple HTTP methods, and error handling. The route `r'/(?<path>.*)'` matches any resource starting with `/` and stores everything after the '/' in a group. The `groups` member of the `Handler` object is filled in with a list of matched groups from the regular expression and is used in conjunction with the `saved` variable to associate resources with values. In the `do_get` method, the value is retrieved unless a `KeyError` indicates it can't be found in which case `fooster.web.HTTPError(404)` is raised. In the `do_put` method, the request body is accessed via `self.request.body` and is stored in `saved`. In the `do_delete` method, the key is deleted unless a `KeyError` indicates it can't be found in which case, as with `do_get`, `fooster.web.HTTPError(404)` is raised.


Response
--------

For every `fooster.web.HTTPRequest`, there is a `fooster.web.HTTPResponse` which handles writing the HTTP response to the client. Within an instance of the `fooster.web.HTTPHandler` object, it is available via the `response` member variable. The only notable member variable in `fooster.web.HTTPResponse` is the response headers (`headers`).


Headers
-------

Headers are represented by the `fooster.web.HTTPHeaders` object, instantiated for each request and response. To set a header, use the `set(key, value)` member method, and to get the value of a header, use the `get(key)` member method. Note that by default, calling `set(key, value)` multiple times will add the header multiple times unless `set(key, value, overwrite=True)` is used. Calling `get(key)` will only give the last added value for this header and `getlist(key)` will get you the whole list of values for this header. Additionally, headers can be removed entirely by the `remove(key)` member method. Setting and getting headers is case insensitive, but the case is preserved when written to the client. This means that `set('Example', 'Header')` and `set('eXaMpLe', 'header')` set the same header and result in `b'eXaMpLe: header\r\n'` in the HTTP header output. Header keys and values can only be strings (instances of Python's `str`).


Example: TODO (could use Referer and Location headers)
-----------------------------

```python
# TODO
```


Beyond
------

In addition to these basic features, fooster-web can also do things like specify custom error handlers by status code in addition to route handlers, receive status messages directly in the return statement between the status code and response, and utilize extensions which add useful functionality for REST web applications. To learn more, read through the [Reference](/fkmclane/python-fooster-web/wiki/Reference) page and through extension pages on the [Home](/fkmclane/python-fooster-web/wiki) page.