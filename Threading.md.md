# Threading

All of the public API methods are meant to be called from the main thread. In most cases you will get a runtime error if the method is invoked from a different thread. The methods are annotated so you should get a warning right in the IDE if not used correctly.

Internally background functions are invoked in parallel (for different tasks).