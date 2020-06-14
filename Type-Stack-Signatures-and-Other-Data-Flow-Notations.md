# Type/Stack Signatures and Other Data Flow Notations

Rather than bolt on a type system on top of a Forth, ActorForth's foundation is a type system upon which we build a forth-ish language. The fundamentals of our type system are defining words with input type/value signatures and output type/value signatures which lets compilers, programmers, or anything wanting to analyse the correctness or behavior of a program quickly understand it without having to dig into the details of how the word is implemented. Developers have been doing things like this for years without strong types and, more recently, type systems have been introduced with various levels of expressiveness and correctness.

On this page we should capture other examples of similar concepts that we can learn from and inspire our ideas and strategies.

## CSP Data Flow Diagrams for Parallel SEAforth Development
by Jeff Fox on Forth Day 2008 SVFIG

Video: [Forth Day 2008 - Jeff Fox (SVFiG)](https://www.youtube.com/watch?v=V8U1Kghy0QI)

PDF: [Stuff](/docs/refdocs/CSP-Data-Flow_Diagrams.pdf)


