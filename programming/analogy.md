# What may a summary forget?

The shortest useful account of the [Hedy exercise](forty-two.md) depends on what someone is going to ask next.

Suppose we retain just one bit about each answer. Did it represent the number 42? This suffices for marking the arithmetic in [our eight rows](answers.tsv). Use the bit to predict the result of the historical comparison instead. Six strings represent 42. Four of them pass the comparison and two fail. There is no function of that bit that recovers the verdict.

Now give the reader control of what the summary must preserve. Ask for the arithmetic verdict, the historical comparison, and exact copying of `42`. The coarsest partition that answers all three questions on these examples is easy to inspect.

| Answers a summary may still identify | Arithmetic | Historical comparison | Exact copy |
| --- | --- | --- | --- |
| `42` | yes | yes | yes |
| `٤٢`, `4٢`, `٤2` | yes | yes | no |
| `042`, `٠٤٢` | yes | no | no |
| `43`, `٤٣` | no | no | no |

Any two rows disagree somewhere. Any two answers in a row agree everywhere we asked. That proves the claim for this finite set. It also tells us what a two-bit code would have to distinguish. Keep the table explaining the code with it.

## A question discovered after the fact

[The later debate about children switching keyboards](https://github.com/hedyorg/hedy/issues/4671#issuecomment-1787463780) supplies another question. Did the answer mix scripts? The second row splits. We need five classes now, even though *none of the three earlier answers changes*. Keeping just the old code makes the new question unanswerable. Keeping a link back to the typed string makes the split possible. Even the original string cannot tell us whether the child changed keyboards on purpose.

This is one way to investigate what a piece of writing adds to philosophy. Start with a set of distinctions we thought adequate. Read the essay. Look for two cases we used to call the same that the author now gives us grounds to distinguish. Equally, look for distinctions we used to insist on that no longer do the work we thought they did. [Crenshaw’s three disputes](dispatch.md) give us both directions. The choice of the questions is itself at stake.

In mathematical terms, a question can be answered from a projection exactly when its answer is constant on each fiber. For a proposed change to the original records, there is a further test. Take two records with the same summary, make the same change to each, then summarize again. If the new summaries differ, there is no well-defined way to make that change using only the old summary. Check also that the change makes sense for both records. [Anne’s two birds](hands.md#annes-bird) agree on the original pixels and disagree when only the sky changes.

This test has a close relative in [Walnut–Burgundy’s Reify experiment](https://github.com/walnut-burgundy/reify/blob/reify/docs/examples/multi-sed.md). Two build plans got the same rejection. Restoring one phone name repaired one plan and exposed an incompatible processor target in the other. In [Albers](https://github.com/walnut-burgundy/albers/blob/albers/two-pixels-side-by-side/README.md) the proposed experiment holds a patch fixed and varies its neighbor. The [question about forgotten structure](https://github.com/walnut-burgundy/albers/issues/3) travels well. The examples here assume neither a law of perception nor a smooth space of changes.

## Who can review the grade?

Try replacing *law professor* with *person who trains home inspectors* or *commercial driving examiner*. A summary such as *someone who decides whether other people are competent* gives us no idea which regulation to investigate.

| What the source actually describes | What could be transferred as a question |
| --- | --- |
| [New York’s home inspection rules](https://dos.ny.gov/system/files/documents/2026/03/home-inspection-professional-licensing-law_03.2026.pdf), §§197-2.8–2.11. The state approves instructors on an experience route or for specified subjects as technical experts. Course providers retain final exams for three years, available for state inspection. | Who vetted the teacher’s competence in this subject? Could an outsider inspect the test that the teacher set? |
| [49 CFR §383.75(a)(1), (5), (7)](https://www.law.cornell.edu/cfr/text/49/383.75). A third-party commercial driver skills examiner may not give that test to an applicant they trained in those skills. The rule specifies common scoring sheets and several ways for the state to check examiners, including co-scoring. | If two people assessed the same performance independently, would they reach the same decision? Who would see a discrepancy? |
| [A Michigan law course](participation.md#whose-property-is-participation). Both classroom participation and the examination matter to the grade. Listening is one of the announced criteria. | What part of this judgment could another reader reconstruct from an anonymous exam script? What observation of the class would be needed for the rest? |

There is a real argument against separating teaching and examining. In [the 2022 withdrawal of a proposed change](https://public-inspection.federalregister.gov/2022-04968.pdf), the federal agency describes the prospect of shorter waits to start work alongside concerns about partiality and safety. Moving the rule across occupations without moving the objection would rig the comparison.

Try a second change. Leave the course, work and passing grade alone. Suppose one employer interviews every graduate and another discards applications below a grade threshold. That hypothetical change moves the cost of a grading disagreement without changing who taught, who marked, or who may practice. An independent second marker could agree completely with the first and leave the employer’s cutoff wholly unjustified.

[Longino’s account of criticism](https://joelvelasco.net/teaching/5330/longino1996.pdf#page=2) (pp. 39–40) supplies a further question. A community can give objectors a hearing and go on exactly as before. She asks for evidence that criticism can actually change what the community accepts. Look for a dispute that changed the marking standard or the use of grades for subsequent applicants. Changing one student’s grade and changing the rule are different events.

[Blackball’s question about the grade](https://github.com/bl4ckb4ll/blackball/issues/332) and [its inquiry into examiners](https://github.com/bl4ckb4ll/blackball/issues/339) are places to look for actual decisions. [Reify’s proposed substitution of occupations](https://github.com/walnut-burgundy/reify/issues/21) needs a choice about whether to follow eligibility, selection for a scarce job, or something else. None of the cited rules tells us how a law school ought to be regulated.

## An experiment for Auto Summarize

Give a reader [Hedy’s grammar](forty-two.md#what-can-a-grammar-tell-us-about-a-designer) alone, then the dated design discussion, then the feminist argument. At each stage let the reader edit the question and see the pair of cases the current summary has merged. Keep each author’s claim and passage separate from the reader’s proposed correspondence. Require a specific way the correspondence could fail. When a new comparison needs information the source never collected, show that gap.

A transformer could propose a correspondence or a shorter account. A small program could refute the claim that the shorter account preserves a specified distinction by returning two records. Neither operation establishes that the chosen distinction matters. For that judgment we need to be able to return to the argument, including the parts that gave us no programming advice at all.

[Back to the question](README.md)
