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


**Friend** <br>

a non member function can access the private and protected members of a class if it is declared as a friend of that class; NOT a member of the class it is friends with 

side note: sometimes, when working with friend classes, you may need to have an empty declaration of a class so that there is no run-time error 

friends only work one-way; if declared, otherwise cannot be implied

**Polymorphism** <br>
If pointer is of type base class and is assigned address of derived, it will only be able to access things from base class, unless its defined again in derived class and the base class function is virtual

say that foo is declared like this in Base: <br>
`Class Base {` <br>
`virtual void foo {return x;}` <br>
`void bar {return y;}` <br>
`}`

`Derived derived;`<br>
`Base *bptr = &derived`

`bptr->foo;`<br>
`bptr->bar;`<br>

Because pointers of class Base can only access members of Base class, this is all allowed. However, because foo is a `virtual` function, it would actually look towards the Derived class definition of foo and execute the code there. `virtual` sort of makes the function smart enough to look at the derived class.

_maybe the slides help_: "what the virtual keyword does is to allow a 
member of a derived class with the same name as one in the base class 
to be appropriately called from a pointer, and more precisely when the 
type of the pointer is a pointer to the base class that is pointing to an 
object of the derived class"

**Operator Overloading** <br>

This is how to overload an operator inside a class:

`Circle operator+(const Circle& C){`<br>
`Circle C1;`<br>
`C1.x = this->x + C.x;`<br>
`C1.y = this->y + C.y;`<br>
`return C1;}`<br>

When you want to call it in main, there's two ways to do it:
`int main() {`<br>
`Circle C3; `<br>
`C3 = C1 + C2`<br>

OR

`C3 = C1.operator+(C2)`<br>







