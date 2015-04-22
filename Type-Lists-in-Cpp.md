# Type lists in C++97 and C++11/14
The C++97/2003 language and standard library have't provided any kind of explicit or implicit support for handling type lists at compile time. There have been several successful attempts to overcome this shortcoming. The most notorious implementations which I am aware of and have used in various projects so far are those provided by Loki (http://loki-lib.sourceforge.net/) and Boost.MPL (http://www.boost.org/doc/libs/1_58_0/libs/mpl/doc/index.html) libraries.

With the advent of C++11/14 things have changed and although not explicitly stated the new standard does indeed provide some limited support for type lists. Being a generalization of std::pair, std::tuple allows to group, store and access objects of arbitrary types. This means that the types of the objects being stored must be held somewhere in the guts of std::tuple, hence the type list. Futhermore, a very limited but indispensable set of template classes and functions is also available allowing one among other things to query the std::tuple size and obtain the type specified by an index. 

# Motivation
- explain drawbacks of Loki and MPL.
- integrates well with existing C++11 code and std lib algorithms without the need of introducing new containers to hold the types 
- a std::tuple becomes both vector of types at compile time and structure at run time.


#Empty type
More text here

#Algorithms:
1. Append
1. IndexOf
1. Insert