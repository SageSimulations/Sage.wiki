There are a number of things I'd like folks who work on this library not to focus on. It's fine to make one or two changes, if they're in keeping with what I've written below, while working on something else, but please, let's not go hog-wild with the tweakage.
## Naming convention

I began this under a modified Hungarian Notation. With the exception of the fact that there's not a lot of point to the type indication aspects of the notation, (i.e. m_myString is okay, where m_lpszMyString might earlier have been used) the notation is fine with me.

## Curly brace style

Everyone argues about this. It is what it is, because my first customer (who funded some of it) demanded it. It'll stay that way, because ... we've got bigger and better things to worry about. :-)

## Multiple classes in the same file

It used to be that editors didn't provide a breakout of the classes in a given file, and the best way to find a class was to browse the file system for its name, but I have chosen to group related classes, interfaces, delegates, enums, etc, together in the same file. There may be some cases where a breakout makes sense, but in general, please leave it as it is.

## LINQ simplifications

There are many places where a for loop or a while loop could be expressed in fewer lines via a LINQ simplification. While I have not converted all of the ones that are appropriately converted, I have looked at many, and chosen to retain the more verbose code for simplicity and clarity of purpose.

## Upversion simplifications

There are many places where newer language constructs can be used, and in some of them, I've converted. I have not done all. Feel free to take some whacks at this, but let's not go too crazy about it. It doesn't necessarily make the code more readable, maintainable, performant, or robust. So let's not make it a passionate pursuit. Stick to bugs and features, mostly?