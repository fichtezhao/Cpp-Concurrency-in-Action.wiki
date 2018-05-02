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


## basic knowledges
###  std::result_of
http://www.cplusplus.com/reference/type_traits/result_of/?kw=result_of

### std::packaged_task
http://www.cplusplus.com/reference/future/packaged_task/


## Promise

http://www.cplusplus.com/reference/future/promise/~promise/

Abandons the shared state (if any) and destroys the promise object.

Note that if other (future) objects are associated to the same shared state, the shared state is itself not destroyed (until all those objects also release it).

If the object is destroyed before its shared state has been made ready (by explicitly setting a value or reference to it), the shared state is automatically made ready containing an exception of type future_error (with a broken_promise error condition).

