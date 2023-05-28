Use ```@route``` to filter requests.

```d
// run this for a single page
@endpoint @route!"/hello" 
void route_example(Request r, Output o) { o ~= "Hello!"; }
```

Also:

```d
// run this for every url that ends with ".html"
// typeof(r) == Request
@endpoint @route!(r => r.uri.endsWith(".html")) 
void route_example(Request r, Output o) { o ~= "Hello!"; }
```


