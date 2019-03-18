**Structs**
Blueprint of a collection of variables.

**Const**
An object can be instantiated as a const object.
However, this means that only const declared member functions can be called. Moreover, it makes the object strictly read-only. The constructor functionality remains as is.

If const keyword gets placed in the very beginning, then it is a function returning a const (eg. const int get() {})
If const keyword gets placed right before {}, then it is a const member function.

Both can be used.

const objects are limited to access only member functions marked
as const.

You can also declare a class as normal, but pass it in as const.