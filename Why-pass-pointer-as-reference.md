[link](https://stackoverflow.com/questions/11277249/how-to-pass-stdunique-ptr-around)

- Meaning of a pass-by-reference in C++ is like as if the caller of the function tells the function "here, you can borrow this object, use it, and modify it (if not const), but only for the duration of the function body." 
- The object is merely being borrowed for a short period of time, there is no actual ownership transfer happening.

1- if you don't want to transfer or share ownership, you should always pass references to the object.

`bool func(BaseClass& ref, int other_arg) { ... }`

Caller:

`if (ptr) {`
  `result = func(*ptr, some_int);`
`} else {`
  `/* the object was, for some reason, either not created or destroyed */`
`}`

This means that any caller has to **promise** that the **reference is valid** and that **it will continue to be valid** throughout the execution of the function body.
