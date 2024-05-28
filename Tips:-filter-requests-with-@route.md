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
@endpoint @route!(r => r.path.endsWith(".html")) 
void route_example(Request r, Output o) { o ~= "Hello!"; }
```

Multiple ```@route```:

```d
@endpoint 
@route!(request => request.get.read("name") == "Andrea") // for example /uri?name=Andrea ...
@route!(request => request.get.read("name") == "Ferhat") // .. and also /uri?name=Ferhat
void with_name(const Request r, Output o)
{
   //
}
```


