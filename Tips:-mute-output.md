If you need to keep your response body empty (and send only headers) you can use ```output = false```.

```d
@priority(1) @endpoint check_method(Request r, Output output)
{
  // Ignore output if http method is HEAD
  if (r.method == Request.Method.Head) output = false; // You can revert this with `output = true` 
}

@endpoint example(Request r, Output o)
{
  o.addHeader("content-type", "text/plain);
  o.addHeader("x-test", "blah");

  o ~= "Hello world"; // This will not be sent to user if http method is HEAD
}
```