


# Core Natural Computer Language

CoreNCL is a conlang designed specifically for this project.

There's a gap between natural languages and programming languages, and this gap can host several kinds of new languages. For example, controlled languages like [Attempto Controlled English](http://attempto.ifi.uzh.ch/site/), or the language used in the interactive fiction engine [Inform7](http://inform7.com/), already fill this gap. So what does CoreNCL bring to the table?

* It doesn't try to feel natural for humans at all cost. Instead, it tries to be natural _for the computer_.
* It is readable and writeable by humans.
* It is liberal when it parses, but it stringifies deterministically.
* The grammar/syntax fits on a postcard.
* The vocabulary is
    * based on [Natural Semantic Metalanguage](https://intranet.secure.griffith.edu.au/schools-departments/natural-semantic-metalanguage/in-brief),
    * borrowed from [Elefen](https://elefen.org/) (not from a natural language),
    * unambiguous, ontologically & logically clear,
    * adapted to a computer's subjective experience.

## Sentences and words

Texts are made of sentences. Sentences are made of words. So far so good. There is a simple set of rules to determine the order of the words in a sentence. There are no exception to these rules.

### Order of words in a sentence

Each word has an [arity](https://en.wikipedia.org/wiki/Arity), just like functions do. For example, `multe` which means _"a lot of"_ has an arity of 1, while `me` which means _"me"_ has an arity of 0. The arity of a word influences its position in a sentence.

| CoreNCL | Arity | Meaning   |
|:-------:|:-----:|:---------:|
| aveses  | 1     | sometimes |
| bona    | 1     | good      |
| mal     | 1     | bad       |
| cosa    | 0     | thing     |
| aveni   | 2     | happen    |
| popla   | 0     | people    |
| esta    | 1     | this      |

```
SENTENCE: mal cosa aveni bona popla aveses.

PARSETREE:
   └─ 0
      ├─ word: aveses
      └─ args
         └─ 0
            ├─ word: aveni
            └─ args
               ├─ 0
               │  ├─ word: mal
               │  └─ args
               │     └─ 0
               │        ├─ word: cosa
               │        └─ args
               └─ 1
                  ├─ word: bona
                  └─ args
                     └─ 0
                        ├─ word: popla
                        └─ args
```