# Which other cases still count?

A tempting answer to the programming-language question is *multiple dispatch*. Allow several arguments to determine what happens, and let a new rule handle their intersection. Try that answer against the argument it is supposed to accommodate.

## Why the criticism seems inconsistent

Read [Kimberlé Crenshaw, *Demarginalizing the Intersection of Race and Sex*](https://ideas.wharton.upenn.edu/wp-content/uploads/2018/07/Crenshaw-1989.pdf#page=11) (1989), starting on pp. 148–49, where she anticipates an objection to her own argument. Then go back to pp. 141–48. Here is her reading of three disputes.

| Dispute | What happened to the comparison? |
| --- | --- |
| *DeGraffenreid* | The employer’s history of hiring white women was allowed to obscure what happened to Black women. |
| *Moore* | Once the claim was treated as specific to Black women, evidence of a wider sex disparity in certain jobs became unavailable to the plaintiff. |
| *Payne v. Travenol* | The plaintiffs could use evidence of a broader pattern of racial discrimination. Black men were excluded from the class that received relief. |

Is she asking for Black women to be treated as similar to other women or as different? Answering either way for all purposes spoils the argument. Distinguish the injury being alleged, the comparisons that could help establish it and the people one can represent. Even the latter two can come apart. *Travenol* is the case to keep if an abridgment makes them look equivalent.

Crenshaw makes an analogy herself. On p. 149 she imagines waiting to summon an ambulance until someone can identify the driver responsible for a collision. The skid marks might not settle which direction the injury came from. Her comparison exposes the cost of making help contingent on that reconstruction. One limit we would put on the analogy is that a decision to send an ambulance does not apportion liability. Carrying everything about emergency care over to adjudication would be a mistake.

## A pair of language designs

[Julia’s designers](https://julialang.org/blog/2012/02/why-we-created-julia/) wanted efficient selection of a method using the types of all the arguments. Both Julia and the Common Lisp Object System offer multiple dispatch. Now give each a function with two methods. One specializes on a floating-point first argument and accepts anything second. The other specializes on a floating-point second argument and accepts anything first. Each body returns its own name.

Use Julia’s `Float64` and Common Lisp’s `double-float`, with ordinary integers as the other inputs. Assume standard method combination in Lisp, only primary methods and no calls to `call-next-method`. These are predictions from the language references.

| Call or change | Julia | Common Lisp, default order | Common Lisp, second argument examined first |
| --- | --- | --- | --- |
| Floating, integer | first | first | first |
| Integer, floating | second | second | second |
| Both floating | ambiguous call | first | second |
| Both floating, after adding a method specialized on both | joint | joint | joint |

Compare the [Julia manual’s worked example](https://docs.julialang.org/en/v1/manual/methods/#Method-Ambiguities) with the HyperSpec on [sorting applicable methods](https://www.lispworks.com/documentation/HyperSpec/Body/07_ffab.htm) and [which methods run](https://www.lispworks.com/documentation/HyperSpec/Body/07_ffb.htm). Reversing argument precedence in Lisp leaves both values in place. It differs from swapping the arguments.

The last row is a successful repair of the ambiguous call. Now delete one broad method and repeat that row. The return value stays the same. The collection of applicable methods has changed. If we had summarized the interaction by recording the winner, we would never notice.

Common Lisp even has [`compute-applicable-methods`](https://www.lispworks.com/documentation/HyperSpec/Body/f_comput.htm) to obtain that collection without running the methods. So we can abandon one purported invention. And the collection still cannot answer which comparisons bear on a claim. Evidence about other people may matter precisely because a rule **doesn’t** apply to them.

## What to ask of a language for decisions

Imagine a language in which the declaration that selects a claimant group also restricts every query about the evidence to that group. Implementing a new, narrower declaration can then destroy a comparison the claimant needs. Give the programmer separate expressions for selecting the claimants, constructing the comparison population and specifying who benefits from the decision. Try to express all three rows of the first table, including the outcomes Crenshaw criticizes. A language for investigating a practice has to be able to describe what went wrong.

The simpler rival is an ordinary query library with three independent arguments. A reason to change the language itself would be evidence that a particular mistaken substitution keeps passing unnoticed, and a rule that prevents it without outlawing justified uses of the same population twice. This is a design conjecture. The dispatch histories supply no evidence of feminist influence.

[María Lugones, *Radical Multiculturalism and Women of Color Feminisms*](https://files.jcrt.org/archives/13.1/lugones.pdf#page=8) (2014, pp. 73–77), makes the comparison harder. On p. 75 she invokes Marx. Reconstructing how capitalism separates a worker from labor requires taking the separation seriously. It hardly commits the investigator to treating them as naturally separable. Likewise one may need the institution’s categories to expose what it does. Lugones asks what becomes of people’s resistance if we let those categories exhaust the account of who they are.

Our proposed language can reproduce the distinctions in a set of decisions. Someone contesting the available categories, or forming a coalition to change them, could disappear from every row.

[Another way to organize a program](hands.md) · [Back to the question](README.md)
