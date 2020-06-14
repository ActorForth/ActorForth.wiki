# Type/Stack Signatures and Other Data Flow Notations

Rather than bolt on a type system on top of a Forth, ActorForth's foundation is a type system upon which we build a forth-ish language. The fundamentals of our type system are defining words with input type/value signatures and output type/value signatures which lets compilers, programmers, or anything wanting to analyse the correctness or behavior of a program quickly understand it without having to dig into the details of how the word is implemented. Developers have been doing things like this for years without strong types and, more recently, type systems have been introduced with various levels of expressiveness and correctness.

On this page we should capture other examples of similar concepts that we can learn from and inspire our ideas and strategies.

## CSP Data Flow Diagrams for Parallel SEAforth Development
by Jeff Fox on Forth Day 2008 SVFIG

Video: [Forth Day 2008 - Jeff Fox (SVFiG)](https://www.youtube.com/watch?v=V8U1Kghy0QI)

PDF: [A Transformational Algebra for Communicating Sequential Process Data-Flow Diagram Statements in Classes of Parallel Forthlet Objects for Design, Automated Place and Route, and Application Development on the SEAforth Architecture.](https://github.com/scherrey/ActorForth/blob/master/docs/refdocs/CSP-Data-Flow_Diagrams.pdf)

`The model of Communicating Sequential Processes has been adapted into various programming languages to allow simplified programming and formal study of parallel systems.  Forthlets are parallel programming objects for the hardware CSP implementation in the SEAforth architecture.  In the CSP approach programs are modeled using data-flow diagrams. The diagrams formally describe the flow of data through parallel programs in template statements in the source code and are instantiated with properties based on position in an array when the Forthlets are placed and routed in compilation.  Instantiated data flow statements in multiple Forthlets running in parallel on SEAforth architecture can using a formal algebra be used to perform design verification, automatic test code and application code template generation, and assist with application debugging.  This paper will introduce the application of a formal algebra and the translation of CSP data-flow diagrams to SEAforth source test code modules used in design, debugging, and for automatic generation of test code and application code templates.`

Interesting because they adopt a CSP concurrency model (SEAforth) which is quite similar to our eventual Actor concurrency model. Jeff compares these "Data Flow Diagram" notations with the typical stack picture comments of original forth. Of course, none of these were typed but he still anticipated the desirability to actually have these notations parsed for testing purposes and even to help development. This is precisely what we're trying to do with our type system. Also to consider is the applicability of this kind of sequence definition as a way to orchestrate multiple actors when we start supporting decentralized systems.
