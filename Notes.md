**What is the benefit of floating points?**
* The decimal is able to “float” allowing you to rewrite the fractional and exponential part of a number 
* This makes it easier to just shift the decimal point and add numbers rather than multiplying
* It also allows the computer to move decimal point as needed for storage

When comparing two float values that are supposed to equal, the comparison might fail because of the loss of precision



**Speed**
* Logical shifts can be useful as efficient ways to perform multiplication or division of unsigned integers by powers of two. Shifting left by n bits on a signed or unsigned binary number has the effect of multiplying it by 2n. Shifting right by n bits on an unsigned binary number has the effect of dividing it by 2n (rounding towards 0).
* When comparing branch or logical operations, the latter is much faster
* Cerr does not store the output message into a buffer, whereas cout and clog do 

**What is the difference between parameter and argument?**
* A parameter is the variable that is passed to the function, whereas arguments are the actual values

**Pointers**<br>
The argument for using pointers is that when passing something by value to a function, you are creating a copy in the function and not really affecting the original memory in stack. Further, C++ is unable to return more than one value. So, it is always good practice to send pass using pointers (sending in addresses pointing to the value) so that you can update the original variables in stack in any function.

"&" reference --> address <br>
"*" deference --> get whatever the address contains <br>

How pointer increments work? <br>
`char *p;`<br>
`char a;`<br>
`p = &a;` <br>
`p += 1;`<br>

When the pointer above is incremented, the pointer now points to the next chunk of memory. Characters only occupy 8 bits of memory, thus incrementing the pointer changes the address to the next subcell (byte). <br>

In C++ `sizeof(int)` gives you the bytes a given variable stores. This also tells you how your pointer is incremented for a given variable type.

The `nullptr` pointer is useful in data structures such as trees or linked lists, where the last member in the structure must point to something. To avoid any random pointing or errors, the last members point to nullptr, which is a pointer to no data.

Addresses on a given machine are all the same size, so pointers are all the same size, no matter what they point to.

When talking about pointers and arrays, it is best to use auxiliary pointers to refer to different pieces of data in an array. While the name of an array results in the address of the first data point in an array, this cannot be "incremented" like pointers can be. Thus, it would be best to store the address of the first data point in a new pointer and then increment the pointer. 

A program counter is a register in a computer processor that contains the address (location) of the instruction being executed at the current time. As each instruction gets fetched, the program counter increases its stored value by 1.

**Calling a function looks like this:<br>**
![](https://i.imgur.com/PUk7SHS.png)


**Hardware Talk**<br>
CPU contains functional units. They don't contain any complicated functions; such functions are emulated using lower operations. It is too costly use hardware to carry out complex operations.

Everything is loaded from the Random Access Memory (RAM) to the register in the CPU/GPU. The GPU is a more specialized CPU, optimized to carry out specific functions. We can write/read into the RAM and load from the RAM into the the CPU/GPU. Several variables can also be packed into one memory block in the RAM, which means that there would have to be some reference address for the subcells in a memory block. This can be done by assigning an address to each subcell.

**Other** <br>

Namespace is just the declaration of scope, it is a keyword. So namespace std calls "std" which is a namespace. We can define our own name  spaces like this:<br>
`namespace space_A{`<br>
    `void foo(){`<br>
        `cout << "test" << endl;`<br>
    `}`<br>
`}`<br>


"std" is a class, calling `using namespace std` instantiates a std object which is used throughout the duration of the program.


**STL** <br>
 
You can do a template class by doing `template <class T>`

You can use a vector the array style with a for loop and an index

or you can use it the STL way, which is to: `svec.push_back(word)`. Essentially, this pushes the element to the back of the vector. 

Its also possible to get the size using `svec.size()`

To get output: You can write it the easy array way 

`for (int i = 0; i < ivec.size(); i++{' <br>
`        cout << ivec[i] << endl;` <br>


**References and Pointers** <br>

References and pointers behave in a similar way; references are less powerful but sometimes more suitable.

References cannot be reseated; it cannot be made null; it must be initialized when declared

but because they must always reference something, its safer; they're easier to access (no need to use * or anything). Also if reference to object is made, it can just be used with a '.' rather than an arrow '->'.


