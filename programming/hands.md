# Both hands or each arm?

Alex is writing a Logo program to draw a skeleton. One natural way to divide the work would put each hand at the end of its arm. He would like to look at the two hands together. He also likes a repeated bit of code because its rhythm tells him where he is. He knows it costs him extra typing.

In [Turkle and Papert’s account](https://dailypapert.com/epistemological-pluralism-and-the-revaluation-of-the-concrete-2/), find Alex just after the robot that walks by vibration. The difficult part of his objection is that he may change his mind about what goes with what. Giving him a procedure named `hands` settles the matter a little too soon.

## Other reasons to want the same facility

[Donald Knuth’s *Literate Programming*](https://www.cs.tufts.edu/~nr/cs257/archive/literate-programming/01-knuth-lp.pdf) (1984, sections A–B and Figure 1) gives an author freedom to introduce pieces in an order a reader can follow. WEB can produce both a document and a Pascal program. [Racket’s literate programming manual](https://docs.racket-lang.org/scribble/lp.html) is unusually clear about which parts get assembled when a document is run.

[Tarr, Ossher, Harrison and Sutton](https://www.cs.ubc.ca/~gregor/teaching/papers/p107-tarr.pdf) (1999, §2, “The First Go-Round”) describe an expression system whose requirements are organized by feature and whose code is organized by object. A change to one feature sends the maintainer to several modules. The maintenance argument for alternative decompositions would survive even if every programmer had exactly the same intellectual preferences.

Now return to [McPherson’s account of Scalar’s feminist ambitions](https://scalar.usc.edu/anvc/feminist-anti-mooc/lets-imagine-feminist-programming-together). In the [guide to reading in Scalar](https://scalar.usc.edu/works/guide2/reading-in-scalar.2), a single page can occur on several paths. The reader can change paths where they meet. The statement of purpose concerns the platform. It leaves open how any one feature came to be and how well it serves that purpose. See [Crenshaw and Lugones](dispatch.md) for what the word *intersection* alone fails to convey.

### A proposal for reading a program

Suppose each hand has one definition. On one path the left hand comes after the left forearm. On another it comes immediately before the right hand. Correct a thumb on either path and both readers see the correction. Switching paths changes neither the order of drawing nor the bindings in the program.

Test the proposal by deleting the left forearm. The page for the left hand could still be reached from the other hand. But if its position was calculated from the end of that forearm, its position is now undefined. A reading path tells us nothing decisive about that dependency. An editor that honestly displays the broken dependency might supply everything needed here.

What does Turkle and Papert’s feminist argument add to this familiar engineering problem? Try giving both paths to students but awarding design marks only for discovering the instructor’s favored decomposition in advance. The duplication and maintenance problems may have been solved perfectly. The objection about who gets to count as an accomplished programmer survives. Conversely, a generous teacher cannot make a language evaluate a fragment whose dependencies it requires and cannot find.

## Anne’s bird

In the same essay Anne is drawing birds of different colors. To make them disappear and reappear one could store their colors, set them to invisible, then restore the saved colors. Anne knows this. She paints over each bird with a second, sky-colored sprite. Her classmates had put sprites beside one another to make something bigger. She puts one over another to make something behave differently.

Here is a paper experiment of our own. Sample a single pixel inside the bird. Start with a red bird, a uniform blue sky and an opaque blue cover. Assume invisible pixels show the sky. Each row starts afresh.

| Observation | Save and hide | Cover the bird |
| --- | --- | --- |
| Before hiding | red | red |
| While hidden | blue | blue |
| Unhide without further edits | red | red |
| While hidden, change just the sky to gray | gray | blue |

Changing the cover as well would defeat the last test. Asking what the bird’s stored color is while hidden would still separate these two constructions. A painter might want a mask that remains visible when the ground changes. Deciding which program is wrong requires knowing the intended effect.

Anyone can arrive at the last row by testing graphics code. Turkle and Papert supply a reason to preserve Anne’s construction in the first place. A summary that calls it an unnecessarily complicated way of hiding a bird has already decided how much of her discovery counts as knowledge.

[What may a summary forget?](analogy.md) · [Back to the question](README.md)
