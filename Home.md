Welcome to the Cpp-Concurrency-in-Action wiki!

## resources
  ### author website
  https://www.manning.com/books/c-plus-plus-concurrency-in-action
 
  ### src code
  https://github.com/bsmr-c-cpp/Cpp-Concurrency-in-Action

 ### learn C++11/14
 http://www.bogotobogo.com/cplusplus/C11

### Video
https://m.youtube.com/watch?v=LL8wkskDlbs

## cv vs future
.....


## basic knowledges
###  std::result_of
http://www.cplusplus.com/reference/type_traits/result_of/?kw=result_of

##std::packaged_task
http://www.cplusplus.com/reference/future/packaged_task/
It is a wrapper with async state to future, which wrap a callable element.
_Std::function, no async state to be transfered_



## Promise


Promise
A promise is an object that can store a value of type T to be retrieved by a future object (possibly in another thread), offering a synchronization point.

On construction, promise objects are associated to a new shared state on which they can store either a value of type T or an exception derived from std::exception.

This shared state can be associated to a future object by calling member get_future. After the call, both objects share the same shared state:
- The promise object is the asynchronous provider and is expected to set a value for the shared state at some point.
- The future object is an asynchronous return object that can retrieve the value of the shared state, waiting for it to be ready, if necessary.

**_The lifetime of the shared state lasts at least until the last object with which it is associated releases it or is destroyed. Therefore it can survive the promise object that obtained it in the first place if associated also to a future._**


http://www.cplusplus.com/reference/future/promise/~promise/

Abandons the shared state (if any) and destroys the promise object.

Note that if other (future) objects are associated to the same shared state, the shared state is itself not destroyed (until all those objects also release it).

If the object is destroyed before its shared state has been made ready (by explicitly setting a value or reference to it), the shared state is automatically made ready containing an exception of type future_error (with a broken_promise error condition).

