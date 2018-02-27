## Set
* A Set is a Collection that cannot contain duplicate elements.
* Sets contain no pair of elements e1 and e2 such that e1.equals(e2)
* At most one null element.
* Set also adds a stronger contract on the behavior of the equals and hashCode operations, allowing Set instances to be compared meaningfully even if their implementation types differ.
![](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/hashset.png)

### General-Purpose Set Implementations
1. HashSet
2. TreeSet
3. LinkedHashSet

### SortedSet
* A Set that further provides a total ordering on its elements. The elements are ordered using their natural ordering, or by a Comparator typically provided at sorted set creation time.
* All elements inserted into a sorted set must implement the Comparable interface
* Furthermore, all such elements must be mutually comparable: e1.compareTo(e2) (or comparator.compare(e1, e2)) must not throw a ClassCastException for any elements e1 and e2 in the sorted set.

### NavigableSet
* A NavigableSet may be accessed and traversed in either ascending or descending order.
* A SortedSet extended with navigation methods reporting closest matches for given search targets.
* Methods lower, floor, ceiling, and higher return elements respectively less than, less than or equal, greater than or equal, and greater than a given element, returning null if there is no such element.
* The return values of navigation methods may be ambiguous in implementations that permit null elements. However, even in this case the result can be disambiguated by checking contains(null). To avoid such issues, implementations of this interface are encouraged to not permit insertion of null elements.

## HashSet
* This class implements the Set interface, backed by a hash table (actually a HashMap instance)
* It makes no guarantees as to the iteration order of the set; in particular
* This class permits the null element.
* That this implementation is not synchronized. 
> Set s = Collections.synchronizedSet(new HashSet(...));

### How HashSet internally work?
All the classes of Set interface internally backed up by Map. HashSet uses HashMap for storing its object internally. You must be wondering that to enter a value in HashMap we need a key-value pair, but in HashSet we are passing only one value.
Actually the value we insert in HashSet acts as key to the map Object and for its value java uses a constant variable. So in key-value pair all the keys will have same value.

## TreeSet
## LinkedHashSet