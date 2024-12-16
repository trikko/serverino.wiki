If you want to run Serverino in a secondary thread, you need to make some adjustments to your program.

Every time Serverino needs to start a new worker, it will launch an instance of your program. To avoid obvious side effects, it is necessary and sufficient to check at the start of your program whether the instance being launched is a Serverino component. If it is, you should start the main loop and then exit. Below is a working example.

```d
import serverino;
import std;
import core.thread;
mixin ServerinoLoop;

int main(string[] args)
{
	// Is this an instance launched by serverino itself?
	if (ServerinoProcess.isDynamicComponent)
	{
		// If daemon launched us, we want to run the main loop...
		mainServerinoLoop(args);

		// ...but we don't want to run the application logic.
		return 0;
	}
       
	// Here we start the daemon in a new thread.
	new Thread({ mainServerinoLoop(args);}).start();

	// Main application logic.
	while(true)
	{
		writeln("Main Thread.");
		Thread.sleep(30.seconds);
	}
}
```