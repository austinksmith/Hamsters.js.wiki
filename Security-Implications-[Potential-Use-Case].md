## Threads are more secure than the main thread

There are some pretty interesting security implications when you take into consideration how the library manages execution of logic. Since threads are sand-boxed environments it's arguable that logic executed within the context of a thread is more secure than logic executed on the main JavaScript thread, this presents a really interesting potential use case though it may be a bit complicated to pull off in practice due to the async nature of using so much threaded logic.

## A potential use case where security or privacy is a concern

An application or framework written entirely around the library where *all* functions (where possible) make use of Hamsters.js where the logic would be executed in a concurrent way across all available threads would be less susceptible to reverse engineering, data manipulation, and other attempts to do other bad things. While there would be a small performance cost with thread communication you should be able to execute all logic in a massively concurrent way that is not only more secure but would also allow for doing N times as much work where N is the number of logical cores available.



