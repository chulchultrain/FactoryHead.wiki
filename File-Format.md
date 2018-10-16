# Input File Format
Name:

\<Name\>

Type:

\<Type\>

Moves:

\<Move\>

There must be the string literals "Name:", "Type:", and "Moves:" on three separate lines in that order.
After each string literal, on lines below it and before the next string literal, you may add lines indicating what you know about that string literal. You may have up to one Name line, two type lines, and four move lines. Putting more than these limits results in undefined behavior.

### First Example file:
Name:

Charizard

Type:

Moves:

### First Example File Explanation:
In this file, we know that the name of the Factory Entry is Charizard. We have indicated we know nothing about the type of the Factory Entry and we know none of the moves of the Factory Entry.

### Second Example file:

Name:

Type:

Moves:

Flamethrower

Fire Punch

Thunderbolt

Ice Beam


### Second Example File Explanation:
In this file, we have indicated that we know the moves of the Factory Entry are Flamethrower, Fire Punch, Thunderbolt, and Ice Beam. We have indicated that we know nothing about the type or species of Pokemon.



