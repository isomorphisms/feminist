# Which answers count as 42?

In June 2022 Alaaeddin Swidan [reported a problem in Hedy’s calculator lesson](https://github.com/hedyorg/hedy/issues/2943). The question was 7 × 6. Type the answer in Arabic-Indic digits, `٤٢`, and the exercise marked it wrong.

There are two quite different things you might now want to know about the person who typed that answer. Can they multiply? Can they reproduce the particular marks `42`? The exercise could penalize a difference in spelling as if it were an arithmetical error.

## How the answer got marked

The [October 2021 design discussion](https://github.com/hedyorg/hedy/issues/1043) used a Hindi program. Before changing Hedy, the contributors had to settle what its target language could do. One contributor [tried Devanagari digits in Python source](https://github.com/hedyorg/hedy/issues/1043#issuecomment-946525378). Another [tried converting strings](https://github.com/hedyorg/hedy/issues/1043#issuecomment-1032798186). Their apparently opposite findings both hold.

| Expression tested in CPython 3.12.16 | Result |
| --- | --- |
| `1 + 1` | `2` |
| `١ + ١` | Syntax error at U+0661 |
| `int("١") + int("١")` | `2` |

The [grammar for integer literals](https://docs.python.org/3/reference/lexical_analysis.html#integer-literals) and [the contract for `int`](https://docs.python.org/3/library/functions.html#int) specify different sets of digits. Even knowing both rules won’t tell you what happens to an answer a student types **while the program is running**.

On July 7 the [Hedy change](https://github.com/hedyorg/hedy/commit/cf3b33c28d8d85387f2bdf2b00b74f96a896abb7) altered the Python emitted for [level 6 equality](https://github.com/hedyorg/hedy/blob/cf3b33c28d8d85387f2bdf2b00b74f96a896abb7/hedy.py#L1523-L1530). Previously it compared the two string representations. Now it converted the numerals on each side to a common script before comparing them. The [regression example](https://github.com/hedyorg/hedy/blob/cf3b33c28d8d85387f2bdf2b00b74f96a896abb7/tests/test_level/test_level_06.py#L165-L177) assigns `٢` and `2` to different variables.

### A small replay

Compare each string with `42`. The last column is a separate arithmetic check.

| Typed | Same spelling | Equal after Hedy conversion | Same base-ten integer |
| --- | --- | --- | --- |
| `42` | yes | yes | yes |
| `٤٢` | no | yes | yes |
| `4٢` | no | yes | yes |
| `042` | no | no | yes |
| `٠٤٢` | no | no | yes |
| `٤٣` | no | no | no |

[All eight cases, with code points](answers.tsv) distinguish visually similar characters. The first two rows might persuade you that Hedy switched to integer equality. A leading zero distinguishes those accounts.

For reproducibility, the replay used just [`NORMAL_PREFIX_CODE` from the same revision](https://github.com/hedyorg/hedy/blob/cf3b33c28d8d85387f2bdf2b00b74f96a896abb7/utils.py#L40-L85) in a fresh CPython 3.12.16 namespace. The expected Python from the linked regression example printed `jahoor!`. These expressions give the three verdicts for each additional answer.

```python
str(answer) == str("42")
convert_numerals("Latin", answer) == convert_numerals("Latin", "42")
int(answer) == 42
```

The last test uses Python’s built-in `int` outside Hedy’s namespace. Changing the common script to `Arabic` preserved all eight comparison results. These are results for the historical helper and comparison expressions. They leave open whether the lesson’s input handling would pass a particular string through unchanged.

## What can a grammar tell us about a designer?

[A later level 6 grammar](https://github.com/hedyorg/hedy/blob/369f65f97dd8f44095c5ef82ecb5bb80c61ae331/grammars-Total/level6.en-Total.lark#L138-L141) permits a sequence of Unicode decimal digits. That rule by itself imposes no requirement that all come from one script.

[Michael Ficarra proposed rejecting mixed literals](https://github.com/hedyorg/hedy/issues/4671) in October 2023. Try reading the eight-script example in his report. [Felienne Hermans replied](https://github.com/hedyorg/hedy/issues/4671#issuecomment-1787463780) with a much shorter example and a bilingual child changing keyboards. Should the program stop to teach the child a convention that a later language will require? At what level? Hermans favored letting the early program run. She also doubted that anyone had consciously made this particular choice in the first place.

A historian who had only the grammar could easily invent an admirable design intention here. A historian who had only the reply could miss the difference between defending a behavior and having set out to produce it.

## What does feminism add to localization?

In [her account of building Hedy](https://www.felienne.com/archives/7668), Hermans credits Swidan with bringing the problem to her attention. In [Hermans and Schlesinger, §2.1](https://vetss.org.uk/wp-content/uploads/sites/165/2025/04/A-case-for-feminism.pdf#page=4), the digit production becomes an example of how a designer’s situation enters a seemingly elementary definition.

Read it alongside [Donna Haraway, *Situated Knowledges*](https://commons.princeton.edu/hum583-f21/wp-content/uploads/sites/283/2021/08/Haraway-Situated-Knowledges.pdf#page=9) (1988, pp. 582–84). Haraway wants a way to hold someone answerable for how a fact came into view. She also warns against granting automatic authority to anyone on the strength of their position. A report from elsewhere can expose an assumption. The new account remains open to examination.

Ordinary localization work could have produced the same conversion routine. The extra question I take from Haraway is who has to explain an anomalous result. If all a researcher keeps is *student answered incorrectly*, the researcher has made the learner available for study and the examiner unavailable. Keep the entered characters, the question, the comparison rule and the verdict together for this example. Now changing the examiner is an experiment too.

[What survives compression?](analogy.md) · [Back to the question](README.md)
