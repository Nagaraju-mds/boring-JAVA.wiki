Welcome to the boring-JAVA wiki!

let's start with Big old JAVA.
- it is big (has millions of libraries, supporting community)
- it is old, 1995 by James Gosling
- it is platform-independent, it requires JVM to read the code and to compile it.


How Garbage Collection works in java.

- https://newrelic.com/blog/best-practices/java-garbage-collection#:~:text=Garbage%20collection%20in%20Java%20is,be%20executed%20by%20a%20JVM.


Eden: The eden space in Java is a memory pool where objects are created. When the eden space is full, the garbage collector either removes objects if they are no longer in use or stores them in the survivor space if they are still being used. This space is considered part of the young generation in the memory heap.

Survivor: There are two survivor spaces in the JVM: survivor zero and survivor one. This space is also part of the young generation.

Tenured: The tenured space is where long-lived objects are stored. Objects are eventually moved to this space if they survive a certain number of garbage collection cycles. This space is much larger than the eden space and the garbage collector checks it less often. This space is considered the old generation in the heap.