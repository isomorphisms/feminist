# Who got the money?

Pay £10 to one adult in a household. Now pay the same £10 to the other instead. Assume the prices, needs and resources of the household are otherwise unchanged.

| Possible weekly receipts | First adult | Second adult | Total |
| --- | --- | --- | --- |
| Pay the first | £70 | £40 | £110 |
| Pay the second | £60 | £50 | £110 |

Does the same amount get spent on the children’s clothes?

## When simplicity settles a question

[Helen Longino, *Cognitive and Non-Cognitive Values in Science*](https://joelvelasco.net/teaching/5330/longino1996.pdf#page=14) (1996, pp. 52–55), asks what happens when two accounts fit the available evidence equally well and a scientist prefers the one with fewer kinds of actors. One model lets the interests of the head of a household stand for those of the family. Another admits people whose interests can diverge.

Suppose the simpler model wins on grounds of parsimony. Someone who wants to know whether other household members get what they want has lost the means to put the question. Longino asks what reason we have for believing that the world is simple in **that particular respect**. She also asks whose authority the simplification can ratify.

This is a contribution to a dispute in philosophy of science about whether the virtues used to choose theories can be divided neatly into intellectual and political ones. Read the ending against pp. 45–48. Longino assembles some virtues she finds at work in feminist science, including taking differences between individuals seriously. She denies that the same virtue has a fixed political significance everywhere. A list of features with feminist scores would defeat the argument.

## An economist’s experiment

[Shelly J. Lundberg, Robert A. Pollak and Terence J. Wales, *Do Husbands and Wives Pool Their Resources?*](https://sjlundberg.weebly.com/uploads/1/1/0/0/110062333/uk_jhr_1997.pdf#page=7) (1997, manuscript pp. 7–12 and 16–20) give the substitution empirical content. The strong income-pooling hypothesis restricts how demand can depend on two incomes. Holding the total and other determinants fixed, redistributing the income between spouses should make no difference.

In Britain a tax allowance often reflected in the father’s pay and an existing payment to mothers gave way to Child Benefit paid to mothers. The researchers compare 1973–76 with 1980–90, leaving out the transition years. Their observations are averages for groups of families classified by income and number of children. Spending on women’s and children’s clothes rose relative to spending on men’s clothes. The authors examine trends and competing explanations and argue against pooling.

The table above is invented. The British reform changed more than an address on an envelope. It changed the form of payment and the amounts some families received. The paper does not observe the same family living both histories. A change in relative clothing expenditures does not measure every member’s welfare. And agreement with Longino on a question worth asking does not establish that the paper was inspired by her.

## What can a type checker settle?

Give a programmer the task of predicting spending. Compare the interfaces below, with all the other inputs fixed. Assume a deterministic calculation with no other access to the household.

```text
predict_spending(total_income)
predict_spending(first_income, second_income)
```

The first function **must** return the same answer on the two rows. A test that congratulates it for doing so is vacuous as a test of pooling. The second function can still add the incomes. It can also make a prediction that differs by recipient. Preserving the option to disagree with a hypothesis costs us one extra input here.

A programmer might keep both incomes but define equality of pairs by equality of totals. That relation is reflexive, symmetric and transitive. It is hopeless as a license to substitute one record for the other in every calculation. Just ask for the first income. The two answers are £70 and £60.

Compare [Haskell 2010 §11.1](https://www.haskell.org/onlinereport/haskell2010/haskellch11.html) on deriving equality with the [GHC library’s advice on extensionality](https://downloads.haskell.org/ghc/9.14.1/docs/libraries/base-4.22.0.0-66f8/Data-Eq.html). The latter recommends that functions respect the equality of their inputs. The Report imposes no such law on every user-defined instance. An ordinary solution is to retain the pair and give the narrower comparison a name like `same_total`.

But consider the programmer who keeps only the total. Equality on totals now behaves impeccably. No type error, no broken law and no further observation available through that interface can reveal what disappeared. The question about the children’s clothes has to reach the designer **before** the choice of data type.

### A possible language experiment

Let an author supply a pair of cases with a question and point to the place where the model receives its inputs. Ask the compiler or a library to show what arrives there in each case. For the table above the first interface would show £110 twice, with the addition marked as the step at which the cases became indistinguishable. The second would show two different pairs. No inference about how the model uses those pairs follows yet.

Whether to flag the addition depends on the question. For *test whether the recipient matters*, report that the comparison has been lost. For *calculate the combined receipts*, accept the same addition. If the system has no record of which question we are asking, it cannot choose between those judgments.

For [Idriç’s investigation of human review of generated programs](https://github.com/isomorphisms/Idric/issues/127), try giving a reviewer the request *test whether the recipient matters* alongside these alternatives. Can the reviewer find the line where a proposed test became incapable of coming out one way? That is a reason to make the discarded distinction inspectable. Whether a language change helps more than a named projection and a good example is still open.

[Who can review the grade?](analogy.md#who-can-review-the-grade) · [Back to the question](README.md)
