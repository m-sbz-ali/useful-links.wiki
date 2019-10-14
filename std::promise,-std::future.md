
ref : [c11-multithreading-part-8](https://thispointer.com/c11-multithreading-part-8-stdfuture-stdpromise-and-returning-values-from-thread/)

std::future     stores a value that will be assigned in future , access value through get() before it is available, will block 
std::promise    promises to set the value in future.
A std::promise object shares data with its associated std::future object.


Thread 1
- create promise:
std::promise<int> promiseObj;
- fetch the std::future object from it
 std::future<int> futureObj = promiseObj.get_future();
- pass it to thrd 2 to set its value
Thread 1 will fetch the value set by Thread 2
int val = futureObj.get();//get blocked until thread 2 sets the value

Thread 2 sets the value
promiseObj.set_value(45);