
ref : [c11-multithreading-part-8](https://thispointer.com/c11-multithreading-part-8-stdfuture-stdpromise-and-returning-values-from-thread/)

* std::future     stores a value that will be assigned in future , access value through get() before it is available, will block 
* std::promise    promises to set the value in future.
* A std::promise object shares data with its associated std::future object.



1. Thread 1 creates promise: std::promise<int> promiseObj;
2. fetch the std::future object from it,  std::future<int> futureObj = promiseObj.get_future();
3. pass it to thrd 2 to set its value
4. Thread 1 will fetch the value set by Thread 2, int val = futureObj.get();//get blocked until thread 2 sets the value
5. Sometime later Thread 2 sets the value, promiseObj.set_value(45);


![](https://thispointer.com//wp-content/uploads/2015/06/promise.png)