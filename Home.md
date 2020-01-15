
# Notes on warnings and failure messages

## Status Informative

For a request that results in a HAPI 1201 error, the server should ideally respond with an HTTP status header with a first line of

```
HTTP/1.1 200 HAPI 1201: OK - no data
```

(This message is what is recommended in the [spec](https://github.com/hapi-server/data-specification/blob/master/hapi-dev/HAPI-data-access-spec-dev.md#appendix-b-json-object-of-hapi-response-and-error-codes).)

Most HTTP servers will respond with the default of

```
HTTP/1.1 200 OK
```

If possible, the server should modify the message that follows the status code 200. The motivation is that if a data request is made for which there are no data in the interval, by default, the body of the response from a HAPI server must be empty (unless `include=header` was specified). The existence of 1201 in the HTTP header allows the client to confirm that the empty body is due to no data being in the requested time interval as opposed to a server problem.

For a request that results in a HAPI 14xx error the server should ideally respond with an HTTP header with a first line of, e.g.,

```
HTTP/1.1 400 HAPI error 1406: unknown dataset id
```

(This message is what is recommended in the [spec](https://github.com/hapi-server/data-specification/blob/master/hapi-dev/HAPI-data-access-spec-dev.md#appendix-b-json-object-of-hapi-response-and-error-codes).)

instead of the typical default of

```
HTTP/1.1 400 Bad Request
```

The motivation for this is that some HTTP clients will not return the response body when the request resulted in a 400 response (for a 400 response, a HAPI server must respond with a body that contains a HAPI JSON object with a HAPI error code which contains more specifics about why the request was invalid). If the client does not have access to the response body, they may be able to determine the HAPI error code by inspecting the HTTP headers if they are available.