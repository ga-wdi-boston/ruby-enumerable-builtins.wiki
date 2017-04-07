My notes after talking with Jeff Horn about his delivery, but before giving the talk:

Intro:
All sorts of things that are lists that are not arrays. Arrays are special lists.

give me a website and ill give you lists

Other things that are lists: files! File.io

Intro research lab:
go to ruby-docs, and take a look at Enumerable. Look at `#` and `.` next to methods to differentiate class and instance methods. Look at instance methods, find some interesting ones and discuss with squads.

Bring a deck of cards. Prop to explain methods:
#any?
#all?
#select etc

Mention new vocab:
- members of _collection_ (or better, _element_ of collection)
- deck of cards. Sometimes element and collection aren't the same. Deck of cards vs simply collection of cards. Collection of developers is called cohort

Point out things used in rails:
```
all, any, min, max, map (collect), reduce (synonyms inject), first, last, to_a (maybe)
```

Interactive doc reading: have one person share, read doc outline, then explain in own words

Go over doc parts of a method: signature, square brackets mean optional, hashes mean block. what it returns.

How to read docs: first, look at code example, then read paragraph text.
 - Every single word important
 - Parts of a method and what to pick out of the docs: name, what goes in, what happens inside, what comes out. multiple scenarios. Make sure to understand different potential outcomes of a method, like with or without a block, 0 1 or 2 args, etc.
