# The singleset library

The singleset library is technically a circular linked list without any chosen head element - this is why it has the name "set" instead of "list". This construction has no starting or endpoint, thus can not be ordered (however, it can be indexed), etc.
One who familiar with the linked list construction of the Linux kernel (list.h exactly) will be familiar with singleset too.

### Element of a set

Elements of a set are structures of any kind whit a common property: all of them has a field of type

`singleset_header`

which is also a `struct` itself with two field pointing the same field of the structure of previous and the next element of the set. What the library does is to handle this two pointers: set them when adding/removing elements, and iterate trough them when looking for an element.

`typedef struct singleset_header`  
`{`  
`    struct singleset_header *previous;`  
`    struct singleset_header *next;`  
`} singleset_header;`  

### Create a set

To create a set is an act of adding an element to a non-existing set:

`singleset_AddElement(NULL, newElement);`

From this point on the set is existing.

### Add element to an existing set
`singleset_AddElement(knownElement, newElement);`

It will insert the element to the set (technically at the moment writing this article: next to the reference element) .
