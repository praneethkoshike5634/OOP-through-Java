# OOP-through-Java
A deeper guide to OOP in Java covers memory allocation, access rules, constructors, inheritance mechanics, polymorphism dispatch, contracts (interface vs. abstract vs. sealed), Object methods, and modern Java idioms—without repeating the high-level summary from earlier.

1. Memory Model & Object Lifecycle

• Heap vs. Stack: Object instances and instance fields live on the heap; local primitive variables and object references live on the stack (or in registers). Assigning Account b = a; copies the reference, not the object.
• Initialization order:
	1. Static fields and static { } blocks (once per class load, parent before child).
	2. Instance fields and { } init blocks (on each new, parent before child).
	3. Constructor body (after super(...) or this(...)).
• Constructors & this / super: A constructor's first statement must be this(...) (chaining within the class) or super(...) (calling parent). If you write no constructor, Java supplies a no-arg default constructor; if you write any constructor, you must explicitly add a no-arg one if needed.
• Garbage collection: Objects become eligible for GC when no strong references reach them. Use try-with-resources (AutoCloseable) for sockets, files, and DB connections rather than relying on finalizers/cleaners.
