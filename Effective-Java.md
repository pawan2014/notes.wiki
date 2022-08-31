# Object creation
## Static factory method vrs Constructor
* Enhance code readability. like valueOf is better than calling new. if multiple constructors then it bring more value where each static method can be named appropriately to represent what it the object returned
* Provide an opportunity to implement logic for returning the cached object, or prepopulated object. once case is immutable class returning same object or create a new object with different values. Like collection has many methods that can make a immutable List to Immutable.
` Set<MyEnum> s = Collections.synchronizedSet(EnumSet.noneOf(MyEnum.class));`
* Code to interface. Below example static method return  one type of subtype of enum. Client call is 
`EnumSet<E> set = EnumSet.[noneOf](https://www.tabnine.com/code/java/methods/java.util.EnumSet/noneOf)(elementType)`
`public static <E extends Enum<E>> EnumSet<E> noneOf(Class<E> elementType) {
        Enum<?>[] universe = getUniverse(elementType);
        if (universe == null)
            throw new ClassCastException(elementType + " not an enum");

        if (universe.length <= 64)
            return new RegularEnumSet<>(elementType, universe);
        else
            return new JumboEnumSet<>(elementType, universe);
    }`






