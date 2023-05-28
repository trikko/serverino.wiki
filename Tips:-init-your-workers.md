```@onWorkerStart``` and ```onWorkerStop```

```d
/+
 When a worker is created, this function is called.
 Useful to init database connection & everything else.
+/
@onWorkerStart
void start()
{
   // Connect to db...
}

@onWorkerStop
void stop()
{
   // Close connection
}
```