In Java, "microtyping" refers to replacing primitive type instances (such as String or Integer) with specific types that denote the role of the instance (such as Password or Age), but otherwise behave in the same way as the primitive they represent.

For example:

    String createUser(String username, String password, LocalDate dateOfBirth, boolean external, boolean admin)

would become:

    UserID createUser(Username username, Password password, DateOfBirth dateOfBirth, External external, Admin admin)

The advantages of this are:

* Improved type safety: Can't pass in the wrong string or boolean value
* Improved documentation: It's possible to see what a instance denotes even if it's poorly or inconsistently named, and also document the return value of methods (which are otherwise unnamed).
* Validation: Optionally, validation can be added to microtype instance creation

but there are also disadvantages, which stem from the Java language lacking low-level language support for this concept:

* Additional lines of code to create and use microtypes
* Increased memory use and garbage collection
* Incompatibility with existing Java and 3rd-party libraries