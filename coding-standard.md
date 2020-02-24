# Why we need coding standard??
Every company follows a different coding standard based on their best practices. Coding standard is required because there may be many developers working on different modules so if they will start inventing their own standards then source will become very un-manageable and it will become difficult to maintain that source code in future.

Here are several reasons why to use coding specifications −

    Your peer programmers have to understand the code you produce. A coding standard acts as the blueprint for all the team to decipher the code.

    Simplicity and clarity achieved by consistent coding saves you from common mistakes.

    If you revise your code after some time then it becomes easy to understand that code.

    Its industry standard to follow a particular standard to being more quality in software.

There are few guidelines which can be followed while coding in PHP.



    Class names
        Only alphanumeric characters
        Multi-word names – each new word starts with a capital letter. Successive capitals are not allowed.

    Abstract classes, Interfaces
        The word “Abstract” comes at the end of the abstract class name, without “_”
        The word “Interface” comes at the end of the interface name, without “_”

    Filenames
        Only alphanumeric characters, underscores, and the dash character (“-“) are permitted.
        Spaces are strictly prohibited.
        File names must map to class names.

    Functions and Methods
        Only alphanumeric characters.
        Underscores are not permitted.
        Function names – camelCase formatting.
        Function names should be as verbose as is practical to fully describe their purpose and behavior.
        Accessors – start with get or set.
        Private and Protected methods – start with “_”. This is the only place the “_” is used in method names.

    Variables
        Only alphanumeric characters.
        Underscores are not permitted.
        Private and Protected variables – start with “_”. This is the only place the “_” is used in variable names.
        camelCase formatting.
        Variables should always be as verbose as practical to describe the data that the developer intends to store in them.
        Names such as "$i" and "$n" are discouraged for all but the smallest loop contexts. If a loop contains more than 20 lines of code, the index variables should have more descriptive names.

    Constants
        Names contain alphanumeric characters and underscores.
        All letters used in a constant name must be capitalized, while all words in a constant name must be separated by underscore characters.
        Example: EMBED_SUPPRESS_EMBED_EXCEPTION


