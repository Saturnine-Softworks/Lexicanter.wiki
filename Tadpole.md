# Tadpole

Thanks to Zhuriel for the creation of Tadpole and its default front-end, and for writing the following explanation.

## Names

All user-defined names not specified in quotes, unless otherwise stated below, must consist of alphanumeric
characters and underscores, with the first character not being a digit. The recommended naming convention
is `snake_case`.

## Definitions

### Character Classes

Classes are defined with the `class` keyword, a name, and a list of characters.

```text
class class_name = 'a' 'b' 'cd';
```

Will create a character class named `class_name` containing the three symbols `a`, `b`, and `cd`.

#### Compound Classes

Classes can also be combined by using the `|` (union) and `&` (intersection) operators.

```text
class union = a | b | 'c' 'd';
```

Will create a class that includes all characters either in class `a` or `b`, as well as the characters `c` and `d`.
Note that references to other classes are written without quotes and literal characters are always written with quotes.
Class references and literal characters can be arbitrarily combined in compound class definitions.

```text
class intersection = a & (b | c);
```

Will create a class containing all characters in class `a` which are also contained in either `b` or `c`.

Intersection has precedence over union, and parentheses can be used to group operations to override precedence.

### Feature Definitions

Features are specified with a name, a list of possible values, and optionally a default value:

```text
feature feat = val1 val2 default val1;
feature feat2 = val_a val_b;
```

If no default value is specified, the feature is absent by default. Absent values cannot currently be
specified explicitly in feature matrices, so if this is required a default value denoting absence
should be used.

To support common notation, unlike other names in the language, feature values may begin with the
characters `+`, `-`, and `*`. These characters can not be anywhere but the first character of the value.

Syllable features are specified by using `syllables feature` instead of `feature`.

### Symbol Definitions

Symbols are defined with the `symbol` command along with a symbol name and feature matrix:

```text
symbol 'a' = [val1];
```

Symbols can also be extracted from class definitions using `symbol class`:

```text
symbol class cls1 cls2;
```

Using `all` instead of a list of class names will use all currently defined classes.

Symbols defined this way will use a fallback feature matrix of all default features.

### Modifier Definitions

Modifiers are defined with the `modifier` command along with the modifier string, type, position, and
feature matrix:

```text
modifier (hard after) '*' = [val_a];
modifier (syl before) '^' = [syl_featureval];
```

The following types are available:

- `hard`: Attaches to symbols and must match for symbol matchers to match by default. Default value.
- `soft`: Attaches to symbols and is ignored for symbol matchers to match by default.
- `syl`: Attaches to syllables and is ignored by most matchers.

The following positions are available:

- `before`: Placed before the core symbol/syllable.
- `after`: Placed after the core symbol/syllable. Default value.
- `at `*n*: Placed after the *n*th character in multi-character symbols. Only applicable to `hard`
  modifiers

Default values for the type and position may be omitted, and if both are default (i.e. `hard after`)
the enclosing parentheses may be omitted as well.

### Segmenters

The `segmentation` keyword allows specifying the segmentation settings. Segmenters are created based
on the available definitions up to the `segmentation` call, so care should be taken with the order of
operations. Currently, the following options are available:

```text
segmentation clear;
```

Resets the segmenter to default, segmenting by unicode characters.

```text
segmentation class all;
```

Configures the segmenter to segment by symbols using all symbols from all currently defined classes.

```text
segmentation class class_1 class_2;
```

Configures the segmenter to segment by the symbols in classes `class_1` and `class_2`, ignoring all
other class definitions.

```text
segmentation symbol;
```

Uses the symbols and modifiers defined in the file to segment the input string.

By default, symbol segmentation is run only once before the first rule is applied. To discard symbol
information and regenerate it from the base string representation, the following command can be used:

```text
segmentation rebuild;
```

### Syllables

By default, no syllable information is added. Trying to match syllables will match entire words.
Using the `syllables` keyword, the method for determining syllable boundaries can be specified.

```text
syllables explicit;
syllables explicit '|';
```

Specifies that the syllable information is explicitly encoded in the input by a separator character.
The default separator is `.`, which can be changed by specifying the separator to use as in the
second example.

Note that the explicit syllable segmenter, unlike the syllable match segmenters listed below, wraps
the symbol segmenter to extract the separator symbols before segmenting the string and therefore must
always be set after configuring symbol segmentation. Calling any `segmentation` directive after
`syllables explicit` will reset the explicit syllable setting.

```text
syllables match (cons vow cons?);
```

Uses a matcher specification (see below) to extract syllables. The syllable boundary generator steps
through the input word, trying to match the given matcher specification. If multiple candidates are
matched, the shortest one which produces a valid next syllable is chosen.

It is also possible to specify multiple syllable types and assign them syllable feature values:

```text
syllables {
    match (cons vow) = [[open]];
    match (cons vow cons);
    bias = 0;
}
```

This format also allows specifying a bias parameter, which is a percentage value which selects which
syllable candidate to use when multiple are found. A bias of 0% will use the earliest possible syllable
boundary, while a value of 100% will use the latest possible. Values in between choose a value by sorting
the list of candidates and picking the value at the corresponding percentage of the number of candidates.

By default, syllable segmentation is run only once before the first rule is applied. To discard syllable
information and regenerate it, the following command can be used:

```text
syllables rebuild;
```

### Macros

Macros can be defined with the `macro` for rules, matchers, and replacers. The type of macro must be
specified in the definition, as in the examples below.

```text
macro matcher m1 = "match";
macro replacer m2 = "replacer";
macro rule m3 = "match" -> replace;
```

Macros are called in the appropriate environments (i.e. as matchers/replacers/sub-rules) by prefixing
them with the `$` character:

```text
let macro_call1 = $m1 -> $m2;
let macro_call2 = $m3;
```

### Configuration

The `config` directive allows setting configuration flags which fine-tune the behavior of **tadpole**.

```text
config strict_match = true;
```

The following configuration flags are available:

| Flag                      | Effect                                                     | Default |
|---------------------------|------------------------------------------------------------|---------|
| `validate_symbols`        | Parses each symbol matcher with the current symbol library | `false` |
| `class_as_string`         | Converts class matchers to sequences of string matchers    | `false` |
| `strict_match`            | Treats all symbol matchers as strict matches               | `false` |
| `loose_match`             | Treats all symbol matchers as loose matches                | `false` |
| `fallback_feature_matrix` | Allows using feature matchers with undefined symbols       | `false` |
| `syllables_priority`      | Prioritizes syllable types in listing order before length  | `false` |
| `normalize`               | Unicode normalizes inputs and definitions                  | `true`  |
| `combine_features`        | Combines feature bindings with the same name               | `false` |

## Rules

Rules are defined with the `rule` keyword, a name, and the rule specifications. Rule specifications
require at least a matcher and a replacer.

```text
rule rule_name = 'a' -> 'b';
```

This will replace all instances of the symbol `a` in the input with `b`.

### Environments

To specify an environment for the match, use the `in` keyword.

```text
rule environment_rule = 'a' -> 'b' in 'pre' _ 'post';
```

At least one side of the environment, pre or post, is required. (There wouldn't be much point in using
the environment otherwise, would there)

#### Exceptions

Enviroments which *exclude* matches can be specified like regular enviroments, except using the `except`
keyword. Exceptions must always be after any regular environment if it is present.

#### Multiple Environments

Multiple environments and exceptions may be combined using the `or` keyword.

```text
rule complex_environment =
    'a' -> 'b' in     _ "bc"
               or     _ "cd"
               except "xy" _
               or     "yz" _;
```

This will match strings containing `abc` or `acd`, but not `xyabc`, `xyacd`, `yzabc` or `yzacd`.

#### Environment Binding Order

When using bindings in environments, it can be important to know how **tadpole** matches environments.

Matchers in environments always evaluate *outwards* from the primary match, meaning that the pre-environment
is evaluated from right to left and bindings listed at the beginning of the environment are not available
closer to the primary match.

### Combinators

There are several ways of combining and modifying rules, which all support arbitrary nesting.

#### Simultaneous Rules

Enclosing multiple rule specifications within curly braces in a rule definition defines a simultaneous
rule, which will first only match all the rule specifications before then performing replacements.

If a rule listed later matches the same section of the string as a previous one, only the effect of
the earlier rule is applied.

#### Sequential Rules

Enclosing multiple rule specifications within curly braces in a rule definition separated by the
`then` keyword creates a sequential rule which applies each of its sub-rules in sequence.

The matches created in the process are merged before applying them. This means if the sequential
rule is included in a simultaneous rule, any sections that are modified are only applied if they
do not interfere with any previous sub-rules in their entirety.

#### Fallback Rules

Enclosing multiple rule specifications within curly braces in a rule definition separated by the
`else` keyword creates a sequential rule which applies the first of its sub-rules which produces
any matches.

#### Converging Rules

By annotating a rule with `#{converging}`, it will be repeatedly evaluated until no more matches
are generated.

#### Directional Rules

By annotating a rule with `#{ltr}` or `#{rtl}`, it will step through the input symbol by symbol from
left to right or right to left respectively, applying the rule at each symbol before proceeding.

#### Filtered Rules

By annotating a rule with `#{filter `*matcher*`}`, where *matcher* is any matcher specification, the
rule will be applied to the input filtered only to symbols which are contained in a match of the
given matcher. Replacements applied to sections of the string which include filtered-out symbols will
trigger an error.

#### Configuration Scope Rules

Annotating a rule with `#{with `*commands*`}`, where *commands* may be any number of `config` directives,
will apply the given configuration temporarily for a rule.

#### Per-Word Rules

Annotating a rule with `#{word}` will apply it to each word in an input separately, instead of the entire
input as one.

## Outputs

Outputs are similar to rules, except instead of their output being used as the input of the next rule,
it is written out instead.

```text
output out1 = 'a' -> 'b';
```

Outputs also support showing the segmentation of the string, in case syllable boundaries etc. are desired.

```text
output out2 = segmentation with ('' '.' ' ');
```

The three strings listed in order are inserted between symbols, syllables, and words.

It is also possible to combine a rule and explicit segmentation:

```text
output out3 = {
    rule = 'b' -> 'c';
    segmentation with ('|' '.' ' ');
}
```

Note that the `rule` and `segmentation` statements within the braces may be in either order.

## Inputs

Input definitions allow the creation of alternate entry points to the sound change specification, for
example enabling the simulation of loan words entering the language from different source languages at
different times.

Each input may contain a segmenter specification and a rule. If only the rule is present, it is written
as a normal rule, except with the `input` keyword.

```text
input in1 = 'a' -> 'b';
```

If no segmenter specifications are present, the current segmenter definition is inherited for the input.

If a segmenter specification is present, the input specification is enclosed in braces and the rule is
specified with `rule =`, if present. If syllable segmentation is specified, it must be after symbol
segmentation.

Finally, `resegment = true;` may be added after the rule (or after the segmenter definition if no rule
is used) to run a full resegmentation after completing the input rule, but before triggering any post
hooks. If only syllable resegmentation is desired, it is recommended to use hooks instead.

```text
input in_complex = {
    segmentation class all;
    syllables explicit;
    rule = 'a' -> 'b';
    resegment = true;
}
```
### Generators

The `generator` keyword can be used to define word generators, which can be used instead of inputs to
generate initial words.

Generators are a special case of replacers with some restrictions and differences in behavior.
Anything which relies on match results and bindings can not be used. The following elements are supported
in generators:

- Symbols
- Strings
- Fully specified feature matrices
- Classes and alternatives with immediate index or distribution bindings
- Random replacers
- Sequences

```text
generator one_syl = (80%)cons vow (30%)cons;
```

Will produce one-syllable words with a distribution of 14% V, 56% CV, 6% VC and 24% CVC syllables.

## Elements

### Base Elements

#### Symbol

A string in single quotes matches a single symbol which is equal to the string. As a replacer,
the symbol is output.

#### String Match

A string in double quotes matches any number of symbols which equal the string. When used as a
replacer, strings are segmented with the current segmenter before replacement. A string replacer
with content that is not segmentable with the current settings results in an error.

#### Null

A null is written as `()` and matches at any position without consuming any input symbols. When
used as a replacer, it outputs nothing and can be used to remove symbols.

```text
rule delete_f = 'f' -> ();
```

#### Wildcard Match

A wildcard matcher is written as `.` and matches any single symbol.

```text
rule all_fs = . -> 'f';
```

#### Boundary Matches

`#` matches at the start or end of a word. This is most commonly useful in environments to add
prefixes and suffixes. `##` matches between two words and can be used to merge words. `##` may also
be used to split words used as a replacer.

```text
rule add_prefix = () -> 'a' in # _;
rule merge_words = ## -> ();
```

#### Syllable Matches

`syl` matches any syllable. If syllables segmentation is not defined, this will match full words.

`^` matches syllable (and by extension word) boundaries. `syl` is a built-in shorthand for `^.+^`

#### Classes

A character class can be matched or replaced simply using its name.

Bindings marked by the `@` symbol are used to map the position within character classes and are
required when using class replacers since no character can be selected without a binding.

```text
rule classes = class1@a -> class2@a;
```

#### Features

Feature matchers are written as a list of features in square brackets. The following elements can be
included in feature matrix:

| Syntax             | Usage             | Example           | Replacer |
|--------------------|-------------------|-------------------|----------|
| *value*            | Feature Value     | `[fval]`          | ✓        |
| `!`*value*         | Exception         | `[!fval]`         |          |
| *name*`@`*binding* | Binding Capture   | `[fname@binding]` |          |
| `<`*binding*`>`    | Binding Insertion | `[<binding>]`     | ✓        |

For a symbol (or syllable) to match a feature matcher, all feature values including those inserted from
bindings must match those in the feature matrix, as well as none of the exceptions. When a match is
successful, the values of all binding captures are extracted from the symbol's feature matrix.

When a binding is added to a feature matcher, the features of the matched symbol are stored in the binding.

When used as a replacer with a feature matrix binding, the values present in the replacer's matrix are
updated in the feature matrix of the binding and a symbol with the appropriate features is searched in
the symbol library.

When used with a syllable or symbol binding, feature replacers attempt to generate a combination of
modifiers which correspond to the replacer's feature matrix and add them to the binding.

When used without a binding, a symbol with all the static feature values and features inserted from
bindings is searched in the symbol library.

Syllable feature matchers and replacers function much the same, however they are written with double
square brackets.

When the `combine_features` flag is enabled, subsequent bindings of the same name will be merged instead
of triggering an error. Features which are not present in the older binding are substituted from the newer
one. Similarly, when matching individual features a newer binding will replace an empty feature value.

#### Bindings

Besides classes, bindings can also be used with any other matcher. This type of binding binds to the content
of the match rather than the position in an alternative or class matcher. Enclosing a class or alternative
matcher in a (additional) set of parentheses also binds to the content.

These bindings can also be used as a matcher or replacer themselves by placing the name in angle
brackets.

```text
rule long_vowel = ( (vowel)@a <a> ) -> <a> 'ː';
```

### Combinators

#### Inversion

Prefixing an element with `!` will match a single symbol if the given element fails to match at
the position, and nothing if it does match.

#### Sequences

A space separated list of elements in parentheses matches or replaces the concatenation of all the
contained elements in sequence.

#### Alternatives

A `|` separated list of elements in parentheses functions similar to a character class matcher or
replacer, but with the elements to match or replace specified directly inside the rule. Like with
classes, bindings are optional for matchers but required for replacers.

#### Repeats

Adding a repeat specifier after any element will match the specified number of repeats, as in the
following table.

| Specifier | Repeats             | Example                                |
|-----------|---------------------|----------------------------------------|
| `?`       | 0 or 1              | `'a'?` matches null or `a`             |
| `*`       | any                 | `'a'*` matches null, `a`, `aa`, etc.   |
| `+`       | at least 1          | `'a'+` matches `a`, `aa`, `aaa` etc.   |
| `{m-n}`   | between `m` and `n` | `'a'{2-4}` matches `aa`, `aaa`, `aaaa` |
| `{n}`     | exactly `n`         | `'a'{3}` matches `aaa`                 |

#### Loose/Strict Matches

By default, symbol matches require hard modifiers to match but ignore soft modifiers. Loose matches,
written by suffixing any matcher with `(~)` relax the requirement on hard modifiers matching for the
given matcher and any matchers contained within. Strict matches are written as a suffixed `(!)` and
instead also require soft modifiers to match.

#### Conjunctions

Combining matchers with `&` requires both sides to produce a match of equal length. Matchers such as
repeats or alternatives which may produce multiple matches are filtered to matches which have at least
one match of corresponding length in the other matcher.

`&&` is a less strict version, which only requires both sides to produce any match and will always
return the left side matches.

## Hooks

Hooks are run before and after each rule and are specified with the `hooks` keyword. Hook definitions
are always enclosed within curly braces, even if containing only one command. Within hooks, transform
rules and the `segmentation rebuild` and `syllables rebuild` commands are allowed.

```text
hooks pre = {
    segmentation rebuild;
}
hooks post = {
    rule hook_rule = () -> 'a' in _ #;
    syllables rebuild;
}
```

### Adding Hooks

It is possible to add additional commands within hooks with the `hooks pre add` and `hooks post add`
commands.

```text
hooks pre add {
    rule pre_hook_rule = 'a' -> () in _ #;
}
```

### Enabling/Disabling Hook Rules

Rules in hooks can be disabled and enabled without updating the hooks:

```text
hooks disable hook_rule;
hooks enable pre_hook_rule;
```

## Branches

The `branch` and `from` keywords allow saving and restoring states of the sound change sequence,
allowing the simulation of branching language evolution and more.

```text
rule rule1 = 'a' -> 'b';
branch branch1;
rule rule2 = 'b' -> 'c';
output out1 = 'c' -> 'd'
from branch1;
output out2 = 'b' -> 'e';
```

After replacing all instances of `a` in the input with `b`, the `branch` command in this example saves
that state with the name `branch1`. After generating the output `out1`, the saved state is restored
with the `from` command.

For an input of `a`, this specification produces `out1` = `d`, `out2` = `e`.

## Randomness

**tadpole** supports pseudorandom application of rules and replacements. Random numbers are generated
with a reproducible PRNG and seeded with a hash of the input, meaning that for the same sound changer
definition and input the output will always stay the same.

### Random Rules

Annotating any rule with `#{`*n*`%}` where *n* is an integer between 0 and 100 will create a rule that
is applied randomly in *n*% of cases and skipped otherwise.

### Random Replacer

Prefixing any replacer with `(`*n*`%)` will use the given replacer in *n*% of matches, and leave the
match unchanged otherwise.

Note that due to the internal representation of match results, this should only be used for replacers
which replace the whole match, not within compound replacers. This restriction does not apply when used 
in generators.

### Distributions

Alternatives and classes can use not only bindings from matchers, but also random distributions defined
in-line. Currently, three types of distributions are defined.

#### Uniform Distribution

```text
rule uniform_distr = 'a' -> ('b' | 'c' | 'd')@(uniform);
```

Chooses an element randomly with an uniform distribution, i.e. choosing each element with equal probability.

#### Zipf Distribution

```text
rule zipf_distr = 'a' -> ('b' | 'c' | 'd')@(zipf 1.0);
```

Chooses an element randomly with a zipfian distribution, i.e. the probability is determined by the position
in the list, with earlier elements more likely to be chosen. The number in the specification is the exponent
parameter, with larger values making earlier values more likely and lower values making the distribution
more uniform, wit `0.0` being equal to an uniform distribution.

#### Explicit Weights

```text
rule weights = 'a' -> ('b' | 'c' | 'd')@(2 1 3);
```

Chooses an element with a probability determined by the corresponding weight. The number of weights must
match the number of elements in the alternative matcher or class.

## Keywords

The following is an alphabetic list of reserved keywords which can not be used as names.
|                |             |           |              |
|----------------|-------------|-----------|--------------|
| `after`        | `all`       | `at`      | `before`     |
| `bias`         | `class`     | `config`  | `converging` |
| `debug`        | `disable`   | `enable`  | `else`       |
| `except`       | `explicit`  | `false`   | `feature`    |
| `filter`       | `generator` | `hard`    | `hooks`      |
| `in`           | `ltr`       | `macro`   | `match`      |
| `matcher`      | `output`    | `post`    | `pre`        |
| `rebuild`      | `replacer`  | `rtl`     | `rule`       |
| `segmentation` | `soft`      | `syl`     | `syllables`  |
| `symbol`       | `then`      | `uniform` | `with`       |
| `word`         | `zipf`      |           |              |