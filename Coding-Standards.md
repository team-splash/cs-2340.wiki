# Naming Conventions
* **Package** names should be comprise only lower-case letters.  If there are two or more words in a package name, then the words should run together, without any inter-word separators or camel case.  For example, "donation" and "tracker" would run together into the package name `donationtracker`.  Because longnameswithoutinterwordseparatorsorcamelcase are difficult to read, package names should be as short as possible.
* **Class** names should be nouns or nouns described by adjectives that indicate what the class represents.  The names should be descriptive but not overly-verbose, unlike some of [these](http://java.metagno.me/).  The names should be in upper camel case.
* **Interface** names should be nouns or adjectives that describe the contract that all of the concrete classes that implement the interface must uphold.  Like class names, interface names should be in upper camel case.  They should not start with an `I` to indicate an interface.  For example, a potential interface name `IDonationTracker` should instead be simply `DonationTracker`.
* **Method** names should be commands that indicate what the method does.  The names should be in lower camel case.
* **Variable** names, like class names, should be nouns or nouns described by adjectives that indicate what the variable represents.  Avoid extremely short names such as `i`.  In the following example,

        for (int i = 0; i < array.length; ++i)
            System.out.println(array[i]);
    the name `i` provides no information.  The variable should instead be named something such as `arrayIndex`.
* **Constant** names should be like variable names semantically, but they should differ syntactically.  Constant names should comprise only upper-case letters and underscores, with underscores separating all of the words in the constant name.