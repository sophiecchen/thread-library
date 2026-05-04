# Thread Library

This thread library is a kernel library on Unix written in C++. This library uses timer interrupts, atomicity, and a FIFO scheduling order. It can be initialized with multiple CPUs. 

My partner and I were responsible for implementing the following functionality for the following objects:
* CPU:
  * Constructor, destructor
* Thread:
  * Constructor, destructor
  * `void join()`: Wait for the thread to finish
  * `void yield()`: Yield the CPU to the next thread
* Mutex:
  * Constructor, destructor
  * `void lock()`: Lock the mutex
  * `void unlock()`: Unlock the mutex
* Condition Variable:
  * Constructor, destructor
  * `void wait(mutex &lock)`: Wait on a condition variable with the associated mutex
  * `void signal()`: Wake up one thread associated with the condition variable
  * `void broadcast()`: Wake up all threads associated with the condition variable

*This project was completed for my operating systems class and is stored in a private repo as per my university's honor code. If you are a involved in recruitment or hiring and would like details on this project, please contact me.*
