# OpenStatSpec Conformance Supplement 0.6

## Status and scope

Status: published with OpenStatSpec `v0.6.0`. The key words **MUST**,
**MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are normative.

This supplement settles the implementation differences collected in
[issue #27](https://github.com/OpenStatSpec/specification/issues/27). It adds
no profile version and changes no contract identifier. The published
conformance manifests, request and plan schemas, and `sql/schema-outline.sql`
stay byte-identical; repository validation pins their SHA-256. The published
profile documents keep their contracts and only gain a pointer to this
supplement.

The supplement is binding for an implementation claim that pins
specification `v0.6.0` or a later release. A claim pinned to an earlier
release stays valid under the documents and manifests of its pin. Within its
scope, a rule here takes precedence over a profile document that is silent or
that leaves the point implementation-defined. No rule here changes the
expected result of a published conformance case.

A claim that pins `v0.6.0` or later and declares one of the profiles below
MUST pass the published manifest and the supplement manifest of that profile.
Each supplement manifest is self-contained: it inherits no case and references
no case of another manifest.

| Profile | Published manifest | Supplement manifest | Cases |
| --- | --- | --- | --- |
| SPSS Syntax Frontend 0.1 | `spss-syntax-frontend-0.1.json` | `spss-syntax-frontend-0.1-supplement-1.json` | 16 |
| SPSS Syntax Frontend 0.2 | `spss-syntax-frontend-0.2.json` | `spss-syntax-frontend-0.2-supplement-1.json` | 14 |
| SPSS Syntax Frontend 0.3 | `spss-syntax-frontend-0.3.json` | `spss-syntax-frontend-0.3-supplement-1.json` | 14 |
| Transformation Plan 0.1 | `transformation-plan-0.1.json` | `transformation-plan-0.1-supplement-1.json` | 2 |
| Transformation Plan 0.2 | `transformation-plan-0.2.json` | `transformation-plan-0.2-supplement-1.json` | 2 |
| In-Place Binding 0.1 | `in-place-transformation-0.1.json` | `in-place-transformation-0.1-supplement-1.json` | 1 |
| SPSS SAV/ZSAV 1.0 | `spss-sav-zsav-1.0.json` | `spss-sav-zsav-1.0-supplement-1.json` | 9 fixtures |

All manifests are in [`../conformance/`](../conformance/). The supplement
manifests use the case shape and keys of their published manifests and are
described in [`../conformance/README.md`](../conformance/README.md). The
Frontend 0.3 adapter claim gate in its profile document stays unchanged. Its
first item, which names the exact `v0.4.0` commit, is met by a claim that pins
`v0.6.0` or a later release, because the Frontend 0.3 manifests and schemas
in that release are byte-identical to `v0.4.0`; every other gate item still
applies. Such a claim runs the 14 supplement cases in addition to the 90
effective Frontend 0.3 cases.

## SPSS Syntax Frontend 0.1

The rules in this section apply to Frontend 0.1. Unless a later section says
otherwise, they also apply unchanged to Frontend 0.2 and 0.3.

### Request validation

A request that does not conform to the request schema of its contract MUST
fail with `request_schema_invalid`. The same code applies to a request whose
input schema declares two variable names that are equal under the
case-insensitive matching rule below, and to a request whose input schema
gives a numeric value label to a string variable. Request validation comes
before lowering, so such a request fails with this code whatever its source
text contains, and no plan is produced.

### Command termination and comments

Every command ends with its terminating period, including the last command of
the program. A program whose last command, or any text after the last
terminated command, has no terminating period MUST fail with
`spss_syntax_error`. Whitespace and, under Frontend 0.3, a complete `/* */`
block comment are not text for this rule, so `EXECUTE. /* note */` is valid
under Frontend 0.3; an unterminated block comment still fails.

A `*` comment and a `COMMENT` command end at the first period that is followed
by whitespace or by the end of the input. Any other period inside them is
comment text. Under Frontend 0.1 and 0.2 a recognized comment still returns
`unsupported_spss_command`, as those profiles state; this rule fixes where
the comment ends. The termination rule is checked first: text after the last
terminated command that has no terminating period fails with
`spss_syntax_error` under every profile, even when it is a comment or an
unsupported command.

### Names

The name characters are letters, decimal digits, `_`, `@`, `#` and `$`. A
period inside a name is part of the name when a name character follows it; a
name never ends with a period, so a period after the last name character
terminates the command. This supplement does not change which characters may
begin a name. Whether a combining mark is a name character is
implementation-defined.

Informative note: because a period followed by a name character stays inside
the name, text such as `F8.2` or `x.RECODE` is one name token to a lexer.
Implementations recognize a format where the grammar expects a format, not by
lexing it differently.

`AND`, `OR`, `NOT`, `TO`, `EQ`, `NE`, `LT`, `LE`, `GT`, `GE`, `BY`, `ALL` and
`WITH`, in any ASCII letter case, are reserved words. A reserved word is never
read as a variable name and is never accepted as an `INTO` target or any other
new target; such a use MUST fail with `spss_syntax_error`.

`NaN` and `Infinity` are not reserved words and may name variables. In an
expression operand position (the value of `COMPUTE` or `IF`, or a comparison
operand) the tokens `NaN` and `Infinity` MUST fail with `spss_syntax_error`,
as the published Frontend 0.2 cases require, even when the input schema
declares a variable of that name.

Keywords stay ASCII case-insensitive. Case-insensitive name matching
(variable resolution, `INTO` target uniqueness and the duplicate-name check of
the request) compares names after the unconditional per-code-point lowercase
mapping: each code point is replaced by its Unicode lowercase mapping,
including the unconditional mappings of `SpecialCasing.txt` and excluding its
conditional, language-sensitive or context-sensitive mappings. Case folding is
not used, so `STRASSE` does not match `straße`, while `ÄRA` matches `ära`.

### Profile boundary

An implementation that claims Frontend 0.1 and receives a request with the
Frontend 0.1 contract MUST refuse each command that Frontend 0.2 or 0.3 adds
(`COMPUTE`, `IF`, `FORMATS`, `VARIABLE LEVEL`, `EXECUTE` and
`ADD VALUE LABELS`) with `unsupported_spss_command`.

Command names are written in full. Abbreviations such as `VAR LAB` and
`VAL LAB` are outside the bounded grammar of every frontend profile and MUST
fail with `unsupported_spss_command`.

### RECODE diagnostics

The `RECODE` diagnostics recorded as informative notes in `v0.5.1` are
normative:

- an `INTO` target that already exists case-insensitively (the command's own
  source, a variable created by an earlier command, or a target repeated in
  the same `INTO` list) MUST fail with `target_already_exists`;
- a comma that joins a literal list with a range or `SYSMIS`, or joins two
  ranges, MUST fail with `spss_syntax_error`;
- a range whose `lower` is greater than its `upper` MUST fail with
  `invalid_numeric_range` under Frontend 0.1 and 0.2 (equal bounds are
  valid); and
- a `RECODE` whose only clause is `ELSE` MUST fail with `spss_syntax_error`.

`RECODE q1 (1 = SYSMIS) INTO r.` and every other `RECODE ... INTO` whose
results are all `SYSMIS`, written or implied by the omitted `ELSE`, determine
a numeric target. The frontend lowers it to a `create` operation whose rule
results and `unmatched` are `system_missing`; it MUST NOT fail with
`target_type_ambiguous`.

## SPSS Syntax Frontend 0.2

The Frontend 0.1 section applies. In addition:

- `Fw` in `FORMATS` means `Fw.0`: `FORMATS target (F8).` lowers to
  `set_format` with width 8 and decimals 0. The width and decimals rules of
  Plan 0.2 are unchanged.
- Slash-separated `FORMATS` groups MUST fail with `spss_syntax_error` under
  Frontend 0.2.
- A unary minus that is not part of a finite-number token, and a function
  call, MUST fail with `spss_syntax_error`, as the published leading-plus case
  already requires for unary plus. A `-` directly followed by a digit remains
  part of the finite-number token, so `-1` is still a number.
- Binary arithmetic (`+`, `-`, `*`, `/`, `**`) in a `COMPUTE` value or inside
  an `IF` predicate MUST fail with `expression_type_unsupported`, as the
  published arithmetic case already requires for `COMPUTE`.
- A comparison between a string operand (a string variable or a quoted
  literal) and a numeric operand MUST fail with
  `expression_type_unsupported`, never `type_mismatch`. `RECODE` selector and
  value-label type errors keep `type_mismatch`.

## SPSS Syntax Frontend 0.3

The Frontend 0.1 and 0.2 sections apply, except that slash-separated
`FORMATS` groups are accepted. In addition:

- The comment ending rule above applies to accepted comments: a period that
  is not followed by whitespace or the end of the input does not end a `*`
  comment or a `COMMENT` command. A program that ends inside a comment
  without its terminating period MUST fail with `spss_syntax_error`.
- `RECODE` accepts slash-separated groups:
  `RECODE varlist (spec)... [INTO targets] [/ varlist (spec)... [INTO targets]]...`.
  The groups lower in source order exactly as the same groups written as
  consecutive `RECODE` commands, so a later group sees the targets created by
  earlier groups. Within one group every pair still reads the state before
  that group.
- `FORMATS` accepts slash-separated groups, which lower in source order
  exactly as consecutive `FORMATS` commands.
- A reversed numeric range such as `5 THRU 3` MUST fail with
  `invalid_variable_range`. `HIGHEST THRU number` and `number THRU LOWEST`
  MUST fail with `spss_syntax_error`.
- The string and number comparison rule applies to every comparison operator,
  including the aliases `NE`, `<>` and `~=` and comparisons under `NOT`.

## Transformation Plan 0.1

- A `recode` with `target_mode=replace` whose `target` is not its `source`
  MUST fail with `target_already_exists`. The check belongs to plan
  validation and does not need a bound dataset.
- A `create` `recode` whose rule results and `unmatched` are all
  `system_missing` determines a numeric target. It is valid and MUST NOT fail
  with `target_type_ambiguous`.

## Transformation Plan 0.2

The Plan 0.1 rules apply to Plan 0.2 `recode` operations. In addition, a
comparison between a string operand and a numeric operand MUST fail with
`expression_type_unsupported`, never `type_mismatch`. A plan whose comparison
uses a string literal fails in plan validation; a plan whose comparison uses a
variable that binds to a string variable fails in binding, before mutation.

## In-Place Transformation Binding 0.1 and 0.2

- An apply of `RECODE q1 (1 = SYSMIS) INTO r.`, or of any `create` `recode`
  whose results are all `system_missing`, creates one nullable numeric
  target. On a profile that permits target creation, the target holds SQL
  NULL in every case. A profile that cannot create a target in one native
  transaction still refuses with `schema_change_not_atomic` before mutation;
  no profile refuses this apply with `target_type_ambiguous`.
- The plan and type diagnostics above apply to a raw plan before mutation,
  with the same codes.
- The compact audit copies `physical_table_schema` from the `dataset` row,
  including NULL.

## SPSS SAV/ZSAV 1.0 catalog

### Identity values

A writer MUST store `dataset.spec_version` as `"1.0"` and
`catalog_identity.schema_version` as the version of
[`../sql/schema-outline.sql`](../sql/schema-outline.sql), which is `1`. An
implementation MUST keep reading, or migrate, catalogs that its own earlier
releases wrote with a legacy value (for example `spec_version =
"spss-sav-zsav-1.0"` or another `schema_version`). This supplement does not
require a reader to accept legacy values written by another implementation.

### Vocabularies

The following catalog columns hold these text values. NULL means the source
declares no value.

| Column | Values |
| --- | --- |
| `variable.measurement_level` | `nominal`, `ordinal`, `scale`, `unknown`; for a source that declares no known level a writer MAY write `unknown` or NULL, and readers treat the two as equal |
| `variable.variable_role` | `input`, `target`, `both`, `none`, `partition`, `split` |
| `variable.display_alignment` | `left`, `right`, `center` |
| `multiple_response_set.category_label_behavior` | `variable_labels`, `counted_values` |
| `multiple_response_set.label_source` | `set_label`, `variable_label` |

A writer MUST write these text values. An implementation whose earlier
releases wrote the numeric strings of the SPSS dictionary codes MUST keep
reading, or migrate, them: for `measurement_level`, `0`
(unknown), `1` (`nominal`), `2` (`ordinal`) and `3` (`scale`); for
`display_alignment`, `0` (`left`), `1` (`right`) and `2` (`center`); for
`variable_role`, `0` (`input`), `1` (`target`), `2` (`both`), `3` (`none`),
`4` (`partition`) and `5` (`split`).

### Attributes

The catalog schema is unchanged. An exporter writes dataset attributes, and
the attributes of each variable, ordered by `attribute_name` compared by
Unicode code point and then by `array_ordinal`. A semantic round trip
compares attributes by name: for each attribute name, the ordered array of
values MUST match; the order of distinct names is not compared.

### Missing-value endpoints

In a `missing_rule` numeric range, a `LOWEST` endpoint MUST be recorded in
`lower_special` with `numeric_lower` NULL, and a `HIGHEST` endpoint in
`upper_special` with `numeric_upper` NULL. The other endpoint holds its
finite value.

### Special numeric values

Turning a NaN source value into SQL NULL is allowed only as a reader policy
that the capability declaration states. Without such a declaration NaN MUST be
stored exactly or refused before mutation.

A negative-zero source value MUST be stored with its exact bits, refused
before mutation, or imported with a reported loss: a `fidelity_event` of the
import operation whose `source_item` names the affected variable. Storing
positive zero without a reported loss is not conformant. A refusal before
mutation follows the atomic preflight failure rule of the profile.

### Physical table schema

`dataset.physical_table_schema` is NULL when the data table is in the catalog
namespace, as the published Dolt binding cases require. A non-NULL value names
the PostgreSQL schema, or the MySQL, MariaDB or Dolt database, that holds the
data table. On SQLite it is NULL. A reader MUST accept both forms.

## SQL dialect profiles

On Dolt, MySQL and MariaDB the server returns positive zero for a negative-zero
parameter. On these profiles negative zero MAY therefore be a declared refusal
before mutation, like NaN and the infinities. In the Dolt boundary matrix the
`negative_zero` case MAY declare `reject_before_mutation` instead of
`accept_bit_exact_round_trip`; [`../sql/dialect-profiles.md`](../sql/dialect-profiles.md)
and the declaration validator accept either. On every profile the special
numeric value rules of the SAV/ZSAV section apply.

## Informative notes kept informative

The remaining informative notes published in `v0.5.1` stay informative:
quoting every identifier as one way to meet the reserved-word preflight, the
string create-target width note of the in-place bindings, the Dolt
completion-check runner note, and the implementation-declared MySQL, MariaDB
and Dolt catalog column types.

## Traceability

Each supplement case names the rulings it covers in its `rulings` key.

| Issue #27 item | Ruling key | Section | Supplement coverage |
| --- | --- | --- | --- |
| 4 | `4` | Request validation | Frontend 0.1, 0.2, 0.3 |
| 5 | `5` | RECODE diagnostics | Frontend 0.1 |
| 6 | `6` | Command termination and comments | Frontend 0.1, 0.3 |
| 7 | `7` | Names | Frontend 0.1, 0.2 |
| 0.1 boundary | `0.1-boundary` | Profile boundary | Frontend 0.1 |
| 8 | `8` | Frontend 0.3 | Frontend 0.3 |
| 9 | `9` | Frontend 0.2 and 0.3 | Frontend 0.2, 0.3 |
| 11 | `11` | Frontend 0.2 | Frontend 0.2, 0.3 |
| 17 | `17` | Transformation Plan 0.1 and 0.2 | Plan 0.1, 0.2 |
| 18 | `18` | RECODE diagnostics, Plan 0.1, In-place binding | Frontend 0.1, Plan 0.1, In-place 0.1 |
| 20 | `20` | Frontend 0.2 and 0.3, Plan 0.2 | Frontend 0.2, 0.3, Plan 0.2 |
| 13 | `13` | Identity values | SAV/ZSAV 1.0 |
| 14 | `14` | Attributes | SAV/ZSAV 1.0 |
| 16 | `16` | Vocabularies | SAV/ZSAV 1.0 |
| 21 | `21` | Special numeric values | SAV/ZSAV 1.0 (generated fixtures) |
| 23 | `23` | SQL dialect profiles | SAV/ZSAV 1.0 (generated fixture), Dolt declaration validator |
| 25 | `25` | Physical table schema | SAV/ZSAV 1.0, In-place 0.1 |
| 1, 2, 3, 10, 15 | `recode-diagnostics`, `lowest-highest-endpoints` | RECODE diagnostics, Missing-value endpoints | Frontend 0.1, 0.2, 0.3, SAV/ZSAV 1.0 |
| Found while verifying | `arithmetic-in-if` | Frontend 0.2 | Frontend 0.2, 0.3 |
| Found while verifying | `abbreviations` | Profile boundary | Frontend 0.1, 0.3 |
| 19, 22, 26, 27, 29 | none | Informative notes kept informative | none |
