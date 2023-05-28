This will redirect every request not ending in ".html" to the .html version.

```d
@endpoint
void redirect(Request r, Output o)
{
	if (!r.uri.endsWith("/") && !r.uri.endsWith(".html"))
	{
		o.addHeader("location", r.uri ~ ".html");
		o.status = 302; // 301 if redirect is permanent, of course.
	}
}
