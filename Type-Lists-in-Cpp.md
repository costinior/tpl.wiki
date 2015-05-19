# Type lists in C++97 and C++11/14
The C++97/2003 language and standard library have not provided any kind of explicit or implicit support for handling type lists at compile time. There have been several successful attempts to overcome this shortcoming. The most notorious implementations which I am aware of and have used in various projects so far are those provided by Loki (http://loki-lib.sourceforge.net/) and Boost.MPL (http://www.boost.org/doc/libs/1_58_0/libs/mpl/doc/index.html) libraries.

With the advent of C++11/14 things have changed and although not explicitly stated the new standard does indeed provide some limited support for type lists. Being a generalization of std::pair, std::tuple allows to group, store and access objects of arbitrary types. This means that the types of the objects being stored must be retained somewhere in the guts of the std::tuple, hence the type list. Futhermore, a very limited but indispensable set of template classes and functions is also available allowing one, among other things, to query the std::tuple size and obtain the type specified by an index. 

# Motivation
One may ask why not use Loki or MPL library? Loki is a powerful library based on policy based classes able to generate complex code by composing small classes (the policies) by means of C++ templates. Both Loki and MPL are based on _custom made_, compile time containers of types and algorithms and therefore, in spite of being very powerful, they introduce additional complexity and incompatibilities with the _STL11_ algorithms. To overcome these drawbacks the **TypeList** library is targeted solely at C++11 onwards compilers and aims to extend the _STL11_ in a natural way. The latest features of the language allow for compact, coherent and easy to understand template code without the need of introducing new type containers with complicated syntax so why not taking advantage of them?. 

# In a nutshell: design and purpose
The idea behind the **TypeList** library is based on the ability of std::tuple to represent collections of heterogeneous objects. As suggested in the introduction it is possible to access by index the types of the objects wrapped by a std::tuple, thus it can be thought as a compile time array of types. In contrast std::vector is a data structure designed to hold objects of same type at run time. The main goal of **TypeList** library is to provide at _compile time_ the same set of algorithms as std::vector's and based on them to develop yet more complex ones.


#Empty type
More text here

#Pack 
More text here


#Algorithms:
1. Append
1. IndexOf
1. Insert
1. Remove
1. Replace
1. Sort
1. SlitAt
1. Tranform
1. TupleSize

#Utils:
1. ScatterHirarchy
1. GenData
1. Map enum values to their names

#Miscellaneous:
is_instantiation_of

#How to install and compile
#Supported platforms