Getting Started
===============

The basic goal of web.py is to associate routes with handlers. Routes are regular expressions that match HTTP resources and handlers are Python objects that implement HTTP methods for these routes.


Routes
------

Routes are standard Python regular expressions that are matched against HTTP resources. The expressions are automatically understood to be the complete resource and so do not do partial matches. This means that the route `/world` will not match the resource `/hello/world`. An example resource could be `/(.*)` which will match any resource beginning with `/`, such as `/hello` or `/world`. It will additionally store the part after the '/' in a group that can be retrieved from the associated handler.


Handlers
--------

Handlers are Python objects that implement HTTP methods by `do_*` member methods. The methods return a status code and content that can be one of string, bytes, or I/O. Access to captured regular expression groups is available via the `groups` member variable. Additionally, request and response information can be read and set via member variables. For example, a handler could implement `do_get` and `do_put` methods to a resource that can retrieve and change a resource via the `GET` and `PUT` HTTP methods.


Example: Hello World
--------------------

```python
import web

class Handler(web.HTTPHandler):
	def do_get(self):
		return 200, 'Hello World!'

routes = { '/': Handler }

httpd = web.HTTPServer(('localhost', 8080), routes)
httpd.start()
```

The above example will start a web server which when a request is made to `/`, will return a 200 status code and 'Hello World!'. First, a `Handler` class is created that inherits from the `web.HTTPHandler` class and implements the `do_get` method. Next, the route `/` is associated with `Handler`. Finally a server is constructed to listen on host 'localhost' and port 8080 with the given routes and the server is started.


Errors
------

An instance of `web.HTTPError` can be raised at any time and it will be handled and cleaned up. For example, if a route such as `/(.*)` is backed by a database but the request resource `/hello` is not present, then `web.HTTPError(404)` should be raised to indicate this. Errors can also optionally contain a message to send to the client such as in `web.HTTPError(400, 'Requests to "/hello" require the "World" header.')`.


Request
-------

TODO: Request


Example: Simple Key-Value Data Store
------------------------------------

```python
import web

saved = {}

class Handler(web.HTTPHandler):
	def do_get(self):
		try:
			return 200, saved[self.groups[0]]
		except KeyError:
			raise web.HTTPError(404)

	def do_put(self):
		saved[self.groups[0]] = self.request.body

		return 200, 'Accepted'

	def do_delete(self):
		try:
			del saved[self.groups[0]]
		except KeyError:
			raise web.HTTPError(404)

		return 200, 'Deleted'

routes = { '/(.*)': Handler }

httpd = web.HTTPServer(('localhost', 8080), routes)
httpd.start()
```

The above example demonstrates regular expression grouping, multiple HTTP methods, and error handling. The route `/(.*)` matches any resource starting with `/` and stores everything after the '/' in a group. The `groups` member of the `Handler` object is filled in with a list of matched groups from the regular expression and is used in conjunction with the `saved` variable to associate resources with values. In the `do_get` method, the value is retrieved unless a `KeyError` indicates it can't be found in which case `web.HTTPError(404)` is raised. In the `do_put` method, the request body is accessed via `self.request.body` and is stored in `saved`. In the `do_delete` method, the key is deleted unless a `KeyError` indicates it can't be found in which case, as with `do_get`, `web.HTTPError(404)` is raised.


Response
--------

TODO: Response


Headers
-------

TODO: Headers


Example: TODO (could use Referer and Location headers)
-----------------------------

```python
# TODO
```


Beyond
------

TODO: mention error handlers, custom status messages, and extensions