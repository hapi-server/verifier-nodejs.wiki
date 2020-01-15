
# Notes on warnings and failure messages

## Status Informative

A request that results in a HAPI 14xx error the server should ideally respond with an HTTP header with a first line of, e.g.,

```
HTTP/1.1 400 Bad Request HAPI 1406
```

instead of just

```
HTTP/1.1 400 Bad Request
```

The motivation for this being recommended is that some HTTP clients will not return the response body when the request resulted in a 400 response (for a 400 response, a HAPI server must respond with a body that contains a HAPI JSON object with a HAPI error code which is more specifics about why the request was invalid). If the client does not have access to the response body, they may be able to determine the HAPI error code by inspecting the HTTP headers if they are available.

