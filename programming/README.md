# What would a feminist programming language be?

A pianist in a Harvard programming course wanted to take apart a program and practice its pieces separately. Her teaching fellow laughed. She was supposed to be able to use a component without knowing what went on inside it. Robin could do that. She could get good grades that way, too.

In [Sherry Turkle and Seymour Papert’s account](https://dailypapert.com/epistemological-pluralism-and-the-revaluation-of-the-concrete-2/) (*Personal Appropriation*, versions published 1990–92), the ability to work that way and the cost of having to work that way coexist. If you had the grades, the finished programs and the language manual, where would you look for the cost?

This is one reason to read [Moon Duchin on the reputation of mathematicians](../README.md#a-person-of-genius) alongside the history of programming. A finished proof may make the route to its discovery seem inconceivable. A finished program may make the route by which somebody learned to write it seem dispensable.

## The question online

In April 2013 [Jade Ulrich described a classroom video](https://scalar.usc.edu/anvc/feminist-anti-mooc/programming) in which Ari Schlesinger asked what feminist programming could look like. [Schlesinger replied](https://scalar.usc.edu/anvc/feminist-anti-mooc/re-programming) about the difficulty of raising that question in a computer science classroom. [Tara McPherson answered](https://scalar.usc.edu/anvc/feminist-anti-mooc/lets-imagine-feminist-programming-together) with the very system in which they were having the conversation. Scalar’s designers had tried to give ideas from women of color about intersectionality a place in an authoring system.

By November the question had become quite specific. Did object-oriented programming commit the programmer to a particular philosophy of subjects and objects? [Jacqueline Wernimont’s November 23 account](https://jwernimont.com/feminist-programming-collecting-resources/) paraphrases a FemTechNet discussion. [A reader on Philosophy Stack Exchange](https://philosophy.stackexchange.com/questions/21296/what-are-entanglements-in-feminist-philosophy/22227) preserved a passage from Schlesinger’s November 26 HASTAC post about Karen Barad. Only the excerpt is used here.

In 2024 Schlesinger and Felienne Hermans returned to language design in [*A Case for Feminism in Programming Language Design*](https://vetss.org.uk/wp-content/uploads/sites/165/2025/04/A-case-for-feminism.pdf). One of their questions concerns what the discipline accepts as a contribution. In §3.1, building a static analyzer and finding out what happens when people use one can land you in different research communities. A search confined to language specifications would miss that division of labor entirely.

## What is an object doing here?

Read Turkle and Papert’s closing discussion of the Macintosh. They welcome the possibility of thinking through the behavior of interacting agents. Earlier, drawing on Carol Gilligan and Evelyn Fox Keller, they distinguish revising a plan in the course of working from the intimacy one can develop with the things one works on. Object orientation interests them partly because it might give that intimacy intellectual standing. They describe both women and men who work by making a plan and others who discover a plan as they work.

There is some historical warrant for their reading. In [*The Early History of Smalltalk*](https://metatoys.org/earlyHistoryST/EarlyHistoryST.html) (1993, abstract and the recollection of Bob Barton in §I), Alan Kay remembers wanting to divide a computer into little computers. Each would have the powers of the whole. A receiver can itself send messages. Treating a receiver as necessarily passive makes a poor prediction about Smalltalk.

Now read [Karen Barad, *Posthumanist Performativity*](https://bpb-us-w2.wpmucdn.com/u.osu.edu/dist/7/101561/files/2023/07/Barad-2003.pdf#page=15) (2003, pp. 812–16, especially p. 815 n. 20). Barad asks what makes it possible to distinguish the things that enter a relation. In an interaction we can specify the parties first. In what Barad calls *intra-action*, a particular material arrangement gives the parties determinate boundaries. This is a claim about what exists. The following programming comparison is ours.

Suppose a program gives two objects the ability to answer each other. That changes who can initiate an action. It can leave entirely untouched the earlier decision that there are two of them. In the [classroom case](participation.md), deciding whether to count a speaker’s utterance or an exchange with a teacher changes what the researcher can attribute to the speaker. Either representation can be implemented in Smalltalk. To sustain an objection to the language we would have to show how its rules make one representation privileged or the other costly.

## Where the argument could change a program

- [Who got the money?](household.md) Helen Longino asks what entitles us to prefer a simpler theory. An argument over income pooling becomes a question about which distinctions a program lets you test.
- [Which answers count as 42?](forty-two.md) A designer’s recollection, a learner’s possible answer, a bug report, a change to equality and an argument over the next restriction. The design history puts a limit on what we can infer from the grammar.
- [Both hands or each arm?](hands.md) A child objects to a decomposition. Compare Scalar, literate programming and software modularity. Then change the sky behind a bird.
- [Who volunteered?](participation.md) Iris Marion Young’s account of bodily possibility leads to an awkward question about grading participation. A syllabus and classroom recordings give different kinds of answers.
- [Which other cases still count?](dispatch.md) Kimberlé Crenshaw’s objection cuts in opposite directions. Julia and Common Lisp give us a way to see how far a comparison with multiple dispatch will go.
- [What may a summary forget?](analogy.md) Try the question first on the answers to a multiplication problem and then on the authority of teachers, examiners and employers.

A question to bring back to each essay is **what would we have been satisfied to explain before reading it?** Sometimes a program already has the suggested facility. Would we now ask for different evidence before agreeing that it solved the problem?
