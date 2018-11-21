# The singleset library

The singleset library is technically a circular linked list without any chosen head element - this is why it has the name "set" instead of "list". This construction has no starting or endpoint, thus can not be ordered (however, it can be indexed), etc.
One who familiar with the linked list construction of the Linux kernel (list.h exactly) will be familiar with singleset too.

### The set

A set is collection of things that all are "equal": there is no order or any other kind of exclusive property of an element. They don't even have to be of the same type; their one common property is only to being part of the same group of items.
In our case the name of an elementary object that is part of the set is **element**. Every element has the common property showing that this element part of the same set which is a tiny structure pointing the next and the previous element. Therefore, the element has to be a `struct` having the aforementioned tiny structure as a field, but this is the only restriction about the type of an element of the same set. There is no even need for elements of the same set to be of the same type - they can be any kind of structure as long as they have the common field by the same name which points to an element of the same set.
To reference a set can be done by reference one of its elements. As they are all "equal" it's equally all the same witch one element is referenced the set to be identified .

### Element of a set

Elements of a set are structures of any kind whit a common property: all of them has a field of type

`singleset_header`

which is also a `struct` itself with two field pointing the same field of the structure of previous and the next element of the set. What the library does is to handle this two pointers: set them when adding/removing elements, and iterate trough them when looking for an element.

`typedef struct singleset_header`  
`{`  
`    struct singleset_header *previous;`  
`    struct singleset_header *next;`  
`} singleset_header;`  

The functions of the singleset library use pointer(s) of this type to operate with the elements. Also, all of them return a bool value that shows whether the action was successful (_true_ value) or not (_false_ value).

### Create a set

To create a set is an act of adding an element to a non-existing set:

`singleset_AddElement(NULL, newElement);`

From this point on the set is existing (and have one element: newElement).

### Add element to an existing set
`singleset_AddElement(knownElement, newElement);`

It will insert the element to the set (technically at the moment writing this article: next to the reference element) .
### Remove an element from a set
`singleset_RemoveElement(element);`

Will "disconnect" the element from the set by setting the pointers of the previous and next elements of this element to the next and the previous elements of the underlining element, respectively. The pointers of the singleset_header struct of the removed element will not change.

### Guess whether the set has only one element
`singleset_IsLone(knownElement);`

Sometimes it can be useful to know whether a set contains exactly one or more than one element (mathematically there is empty set but a singleset containing less than one element can not exist). Well, a set has one and only one element in case when there is a known element of it and that element's both pointers point the same element, which is that known element itself. To make life easier there is the function above to tell this property of the set.

### Look for an element in a set

In the special case when the set has elements all of the same type (which is, by the way, not obligatory) there is a macro that crawls through the set and gives the first element that have a field having a given value:

`singleset_PickElement(knownElement, type, headerField, searchedField, searchValue)`

where _knownElement_ is a pointer to a singleset_header field of an element of the set, _type_ is the type of the element (containing the singleset_header field), _headerField_ is the name of the field that is type of singleset_header, _searchField_ is the name of the field whose value is needed to watch for and _searchValue_ is the value that should be found.

For example, suppose we have a set with elements of type `struct sample { int intField, struct singleset_header listHeader, char *stringField }` and we're looking for an element that have its intField valued 4. Our call for the macro above will look like `struct sample *foundElement = singleset_PickElement(knownElement, struct sample, listHeader, intField, 4)`