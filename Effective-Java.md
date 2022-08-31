# Object creation
## Static factory method vrs Constructor
* Enhance code readability. like valueOf is better than calling new. if multiple constructors then it bring more value where each static method can be named appropriately to represent what it the object returned
* Provide an oppurtunity to implement logic for returning the cached object, or prepopulated object. once case is immutable class returning same object or create a new object with different values. Like collection has many methods that can make a immutable List to Immutable.
` Set<MyEnum> s = Collections.synchronizedSet(EnumSet.noneOf(MyEnum.class));`






