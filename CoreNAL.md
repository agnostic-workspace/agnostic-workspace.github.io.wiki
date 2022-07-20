


# Core Natural Agnostic Language

CoreNAL is a conlang designed specifically for this project.

There's a gap between natural languages and programming languages, and this gap can host several kinds of new languages. For example, controlled languages like [Attempto Controlled English](http://attempto.ifi.uzh.ch/site/), or the language used in the interactive fiction engine [Inform7](http://inform7.com/), already fill this gap. So what does CoreNAL bring to the table?

* It doesn't try to feel natural for humans at all cost. Instead, it tries to be natural _for any agent_, computers, aliens, angels, cats, you name it. Wait, no cats.
* It is readable and writeable by humans.
* The grammar/syntax fits on a postcard. It is prefix notation all the way down, VSO.
* The vocabulary is
    * based on [Natural Semantic Metalanguage](https://intranet.secure.griffith.edu.au/schools-departments/natural-semantic-metalanguage/in-brief), NSM4 65-words version 2022,
    * constructed by concatenating [Elefen](https://elefen.org/) words (ex: ESITUA, be somewhere),
    * unambiguous, ontologically & logically clear.

## Why cats

The truth is NSM is entangled in human cultures. Why would "people" be a prime, if the speaker is not human? Communication is not a human thing. Aliens in a distant galaxy (or cats in a distant future) would communicate, and then NSM would be different. Why should we care? Because we're currently teaching programs how to think, and there's no way a program can experience _what it's like to be human_.

## Why a conlang

1. You don't get away with English, especially if you're [Imprisonned in English](https://global.oup.com/academic/product/imprisoned-in-english-9780199321506?cc=fr&lang=en&), and think that we need to "reach a more universal, culture-independent perspective on things".

2. A conlang lets you build words without ambiguity, without overloading, without polysemy, ready to be grounded in direct subjective experience.

## Why Elefen

Being an a posteriori language, based on Mediterranean languages, LFN feels like a comfortable and familiar "cradle" language. It is richer and more capable than Toki Pona, less ugly and awkward than Lojban.

# Primes dot filter dot convert dot concatenate

I am not working on NSM primes, saying the list is wrong or something. I'm not working on it for decades, I'm not an expert, and my goal is different anyway. I just need to adapt this to my own work. This means filtering the primes, converting them into something I can use, and probably add a few ones.

## Adaptation

CoreNAL is meant to be a language for programs. Hence,
* It must be universal, where "universal" means "whole universe" rather than "whole mankind",
* It must be mathematically defined,
* It must be grounded in a program's subjective experience.

My primes need to be typed. They take arguments, and these arguments should have types.

Their meaning can be "kept fuzzy", as long as they are associated with a determined calculation method.

Generally speaking, "humans" become "agents". Agents are things that CAN and that DO. Agents can be animals, humans, or programs.

When 2 Elefen words are concatenated, if the end of the first word is the same as beginning of the second word, we merge them, like this:
- MULTE + TEMPO = MULTEMPO

Polysemy is avoided by creating special words. For example BE (SOMEWHERE) and BE (SOMETHING/SOMEONE) would both be turned into the word ES of Elefen. This isn't satisfactory, so two words are created, ESITUA (ES+SITUA) and ESIDENTIA (ES+IDENTIA) to avoid ambiguity, and ease parsing/programming.

## Types

* `Cosa` (thing)
  * `Dato` (datum)
    * `Clase` (type)
    * `Frase` (sentence, expression)
    * `Cuantia` (quantity, count)
    * `Grandia` (size)
    * `Evalua` (good/bad evaluation)
    * `Veria` (true/false, boolean)
    * `Identia` (identity)
  * `Ajente` (agent)
  * `Loca` (location)
  * `Momento` (moment)
  * `Ves` (occurence)
  * `Longia` (duration)
  * `Aveni` (event)
    * `Ata` (action)


## Primes conversion

* Substantive words
  * Subject/deictic
    * NSM version: I~ME, YOU
    * CoreNAL: `ME`, `TU`
  * Subject/some
    * NSM version: SOMEONE
    * CoreNAL: `ALGAJENTE`
  * Object/some
    * NSM version: SOMETHING~THING
    * CoreNAL: `COSA`
    * Comment: _Should disappear because we need typed stuff._
  * Subject/all
    * NSM version: PEOPLE
    * CoreNAL: `AJENTES`
  * Partonomy
    * NSM version: PART
    * CoreNAL: `PARTEDE`
    * Comment: _Unsure about type and usage._
  * Taxonomy
    * NSM version: KIND
    * CoreNAL: `CLASEDE`
    * Comment: _Needs genls/isa distinction._
  * Embodiment
    * NSM version: BODY
    * CoreNAL: `REALI`
    * Comment: _Unclear. I suppose a running program would be the embodiment of its source code. The perceived would be the embodiment of the percept._
* Determiners
  * Reference/modifier
    * NSM version: THIS
    * CoreNAL: `ESTA`
    * Comment: _Modifier version, must be applied to a substantive._
  * Reference/stand-alone
    * NSM version: THIS
    * CoreNAL: `ESTACOSA`
    * Comment: _Stand-alone version, points to what we're talking about._
  * Similarity
    * NSM version: THE SAME
    * CoreNAL: `MESMA`
  * Distinction
    * NSM version: OTHER~ELSE
    * CoreNAL: `OTRA`
  * Count
    * NSM version: ONE
    * CoreNAL: `UN`
  * Count
    * NSM version: TWO
    * CoreNAL: `DU`
  * Selection
    * NSM version: MUCH~MANY
    * CoreNAL: `MULTE`
  * Selection
    * NSM version: LITTLE~FEW
    * CoreNAL: `POCA`
  * Selection
    * NSM version: SOME
    * CoreNAL: `ALGA`
  * Selection
    * NSM version: ALL
    * CoreNAL: `TOTA`
* Descriptors
  * Evaluation
    * NSM version: GOOD
    * CoreNAL: `BONA`
  * Evaluation
    * NSM version: BAD
    * CoreNAL: `MAL`
  * Size
    * NSM version: BIG
    * CoreNAL: `GRANDE`
  * Size
    * NSM version: SMALL
    * CoreNAL: `PETI`
* Mental
  * Processing
    * NSM version: THINK
    * CoreNAL: `PENSA`
    * Comment: _For a program, calculating is thinking._
  * Knowledge
    * NSM version: KNOW
    * CoreNAL: `SABE`
  * Desire
    * NSM version: WANT
    * CoreNAL: `VOLESTENDE`
  * Desire
    * NSM version: DON'T WANT
    * CoreNAL: `VOLEVITA`
    * Comment: _This is not the absence of desire to reach, this is the presence of desire to avoid._
  * Internal perception
    * NSM version: FEEL
    * CoreNAL: `SENTI`
    * Comment: _This is interoception only._
  * External perception
    * NSM version: SEE, HEAR
    * CoreNAL: `SENSA`
    * Comment: _A program has an input, no matter what._
* Communication
  * Expression
    * NSM version: SAY
    * CoreNAL: `ESPRESA`
    * Comment: _The NSM prime SAY is also used to communicate with gesture or tone of voice, so we're using "express" instead of "say"._
  * Content
    * NSM version: WORDS
    * CoreNAL: `DATOS`
    * Comment: _We're using "data" instead of words, since it can be anything._
  * Truth
    * NSM version: TRUE
    * CoreNAL: `VERA`
* Dynamic
  * Event
    * NSM version: HAPPEN
    * CoreNAL: `AVENI`
  * Action
    * NSM version: DO
    * CoreNAL: `FA`
  * Movement
    * NSM version: MOVE
    * CoreNAL: `MOVE`
    * Comment: _This one will clearly need a little love._
* State
  * Situation
    * NSM version: BE (SOMEWHERE), BE (WITH)
    * CoreNAL: `ESITUA`
    * Comment: _Broadly situates something in its surroundings._
  * Identity
    * NSM version: BE (SOMEONE/SOMETHING)
    * CoreNAL: `ESIDENTIA`
  * Existence
    * NSM version: THERE IS
    * CoreNAL: `ONAVE`
* Possession
  * Alienable possession
    * NSM version: (IS) MINE
    * CoreNAL: none
    * Comment: _This one just doesn't make it through. Alienable possession is not some essential universal notion, but a complex human construct._
* Life & death
  * Activity
    * NSM version: LIVE
    * CoreNAL: `ATIVA`
    * Comment: _Life is what separates agents from objects. `ATIVA` means "is an active agent"._
  * Superstition
    * NSM version: DIE
    * CoreNAL: none
    * Comment: _The idea that "DIE represents a deeper and more existential event than simply coming to the end of one’s life [...]", which would be "necessary to provide ingredients for various notions of life after death", smells like a really complex human construct._
* Time
  * Localization
    * NSM version: TIME~WHEN
    * CoreNAL: none
    * Comment: _Welcome to the fuzzeria._
  * Localization
    * NSM version: TIME
    * CoreNAL: `VES`
    * Comment: _Like in "the next time it happens", or "every time"._
  * Localization
    * NSM version: TIME
    * CoreNAL: `MOMENTO`
    * Comment: _Like in "they arrived at the same time"._
  * Duration
    * NSM version: TIME
    * CoreNAL: `TEMPO`
    * Comment: _Like in "how much time does it take"._
  * Deictic
    * NSM version: NOW
    * CoreNAL: `AORA`
  * Converses
    * NSM version: BEFORE
    * CoreNAL: `ANTE`
  * Converses
    * NSM version: AFTER
    * CoreNAL: `POS`
  * Duration
    * NSM version: A LONG TIME
    * CoreNAL: `MULTEMPO`
    * Comment: _Compared to what? Appears to be compound (big+duration). Might be deleted._
  * Duration
    * NSM version: A SHORT TIME
    * CoreNAL: `POCATEMPO`
    * Comment: _Compared to what? Appears to be compound (small+duration). Might be deleted._
* Space
  * Localization
    * NSM version: PLACE~WHERE
    * CoreNAL: `LOCA`
    * Comment: _For a program, that would be locations in a file system, in variables, or on the internet._
  * Deictic
    * NSM version: HERE
    * CoreNAL: `ASI`
  * Converses
    * NSM version: ABOVE
    * CoreNAL: `SUPRA`
    * Comment: _Parent node is "above" its children in a tree._
  * Converses
    * NSM version: BELOW
    * CoreNAL: `SU`
    * Comment: _Child node is "below" its ancestors in a tree._
  * Distance
    * NSM version: FAR
    * CoreNAL: none
    * Comment: _Makes sense for a human, not for a program._
  * Distance
    * NSM version: NEAR
    * CoreNAL: none
    * Comment: _Makes sense for a human, not for a program._
  * Containment
    * NSM version: INSIDE
    * CoreNAL: `AINTERNA`
  * Contact
    * NSM version: TOUCH
    * CoreNAL: `ASEDE`
    * Comment: _TOUCH is for a human, here we're talking about r/w "access"._
* Logic
  * Negation
    * NSM version: NOT
    * CoreNAL: `NO`
  * Capability
    * NSM version: CAN
    * CoreNAL: `POTE`
  * Possibility
    * NSM version: MAYBE
    * CoreNAL: `CISA`
  * Condition
    * NSM version: IF
    * CoreNAL: `SI`
  * Causation
    * NSM version: BECAUSE
    * CoreNAL: `CAR`
  * Intensification
    * NSM version: VERY
    * CoreNAL: `MULTE`
  * Augmentation
    * NSM version: MORE
    * CoreNAL: `PLU`
  * Similarity
    * NSM version: LIKE
    * CoreNAL: `COMO`

## Syntax draft

```

someone thinks (something good/bad) about something

    PENSA <Ajente> EVALUA <Evalua> <Cosa>

someone thinks like this: "--"

    PENSA <Ajente> COMO <Testo>

someone thinks that (...)

    PENSA <Ajente> <Frase>

someone knows something
someone knows that (...)

    SABE <Ajente> <Frase>

someone knows something about something

    SABE <Ajente> SUR <Dato> <Cosa>

someone knows when/where/who/what/why (...)

    SABE <Ajente> CUANDO <Frase>
    SABE <Ajente> DO <Frase>
    SABE <Ajente> CI <Frase>
    SABE <Ajente> CUAL <Frase>
    SABE <Ajente> PERCE <Frase>

someone wants something

    VOLESTENDE <Ajente> <Frase>

someone wants to do/know/... something

    VOLESTENDE <Ajente> FA ERE <Ata>
    VOLESTENDE <Ajente> SABE ERE <Frase>
    ...

someone wants someone to do/know/... something

    VOLESTENDE <Ajente> FA <Ajente> <Ata>
    VOLESTENDE <Ajente> SABE <Ajente> <Frase>
    ...

someone wants something to happen

    VOLESTENDE <Ajente> AVENI <Aveni>

idem
    VOLEVITA

someone feels (something good/bad) (in part of the body)

    SENTI <Ajente> <Evalua>

someone feels like this: "--"

    SENTI <Ajente> COMO <Testo>

someone sees/hears something

    SENSA <Ajente> <Dato>

someone says something

    ESPRESA <Ajente> <Frase>

someone says something to someone

    ESPRESA <Ajente> A <Ajente> <Frase>

someone says (something good/bad) about something

    ESPRESA <Ajente> EVALUA <Evalua> <Cosa>

someone says something like this: "--"

    ESPRESA <Ajente> COMO <Testo>

someone says something using something

    ESPRESA <Ajente> PAR <Frase> <Cosa>

something happens

    AVENI <Aveni>

something happens to someone/something

    AVENI A <Cosa> <Aveni>

something happens in a place

    AVENI EN <Loca> <Aveni>

someone does something

    FA <Ajente> <Ata>

someone does something to something

    FA <Ajente> A <Ata> <Ajente>

someone does something using something

    FA <Ajente> PAR <Ata> <Cosa>

someone does something with someone

    FA CON <Ajente> <Ajente> <Ata>

someone does (something good/bad) to someone

    FA <Ajente> EVALUA <Evalua> <Ajente>

someone moves in (some place)

    MOVE <Ajente> <Loca>

something is like something

    ESIDENTIA <Cosa> COMO <Cosa>

something is big/small

    ESIDENTIA <Cosa> GRANDIA <Grandia>

something is of (some kind)

    ESIDENTIA <Cosa> CLASE <Clase>

someone is who

    ESIDENTIA <Ajente> CI

something is in (some place)

    ESITUA <Cosa> <Loca>

someone is with someone

    ESITUA <Ajente> CON <Ajente>

there is something in (some place)

    ONAVE ESITUA <Cosa> <Loca>

there are (N) kinds of (some type)

    ONAVE CONTA <Cuantia> CLASE <Clase>

someone touches something

    ASEDE <Ajente> <Cosa>

someone can do something

    POTE <Ajente> <Ata>

someone must do something

    NO NO POTE <Ajente> <Ata>

(something good/bad) can happen

    POTE <Evalua> AVENI ERE

```
