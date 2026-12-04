# Configuration

Versioned TOML files define validation policy. Registration and semantic export use separate typed policies so that an export representation cannot silently change whether a source is accepted. Venue and repository identity live in separate registries.

```text
config/
|- export-profiles/
|  |- aaai-conference.toml
|  |- acl-publications.toml
|  |- acm-publications.toml
|  |- classical-bst.toml
|  |- eamt-conference.toml
|  |- ieee-publications.toml
|  |- information-processing-society-of-japan-english.toml
|  |- information-processing-society-of-japan-japanese.toml
|  |- japanese-society-for-artificial-intelligence-journal.toml
|  |- journal-of-natural-language-processing-japanese.toml
|  |- legacy-arxiv-article.toml
|  |- lrec-language-resources.toml
|  |- machine-learning-conferences.toml
|  |- modern.toml
|  |- natbib-full-author-names.toml
|  `- springer-lncs.toml
|- policies/
|  |- archive.toml
|  |- modern.toml
|  |- acl.toml
|  `- classical-bst.toml
`- registries/
   |- venues.toml
   `- repositories.toml
```

## Loading

Defaults are embedded in the Rust binary/extension, so missing checkout files do not make basic analysis unusable. The current CLI and Python API select these embedded validation and export profiles by ID. Applications that load the checked-in TOML files must accept a snapshot only when every file has schema version 1 and passes typed validation; a request must never observe a partially reloaded registry.

Rust hosts can inject immutable `VenueRegistry` and `RepositoryRegistry` snapshots through `AnalysisOptions`. Omitting a snapshot selects the embedded registry; supplying an explicitly empty snapshot disables it. This keeps the CLI/Python defaults deterministic while allowing externally managed registries without introducing adapter-side rules.

## Policy shape

```toml
schema_version = "1"
profile = "team-strict"
field_case = "canonical"
field_order = ["title", "author", "booktitle", "pages", "year", "doi", "url"]
citation_key_pattern = '^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$'
forbidden_fields = ["file", "timestamp"]
url_policy = "allow"
arxiv_representation = "eprint"
prefer_braces = true

[required_fields]
article = ["author", "title", "journal", "year"]
inproceedings = ["author", "title", "booktitle", "year"]

[rules."LAB-KEY-002"]
enabled = true
severity = "warning"
blocking = true
```

`field_case` is `lowercase`, `canonical`, or `preserve`. `url_policy` is `allow`, `discourage`, or `forbid`. Rule entries may override enabled state, severity, and blocking independently. Omitted registered rules use embedded defaults; an unknown code is an error.

The syntax style catalog includes `BIB-SYNTAX-006`, which normalizes each simple horizontal whitespace gap adjacent to a field's `=` to one space, `BIB-SYNTAX-007`, which reports percent comments located inside an entry, `BIB-SYNTAX-008`, which reports an unsafe raw TeX-special character in a field value that can be emitted as TeX text, and `BIB-SYNTAX-009`, which safely replaces line boundaries inside braced or quoted field values with one space. The value-line fix retains braces and all other BibTeX bytes, including title case-protection groups. The equals-whitespace fix never rewrites a gap containing a line break or comment. Inline percent comments are diagnostic only and should be moved between entries manually.

`BIB-SYNTAX-008` covers raw `%`, `&`, `#`, and `_` in text mode, raw `^` in text mode, and an unmatched `$`. Plain `%`, `&`, `#`, and `_` in conventional prose fields receive safe backslash fixes; a literal caret uses `\textasciicircum{}` and an unmatched dollar uses `\$`, both with confirmation because they can represent unfinished TeX. Complete `$...$`, `$$...$$`, `\(...\)`, `\[...\]`, and `\ensuremath{...}` spans preserve math syntax, although raw `%` remains unsafe and raw `#` requires review within math. A math delimiter pair must close within the same balanced brace group and optional argument scope; delimiters cannot become valid merely by pairing across either boundary. Paired dollar signs are therefore interpreted as math; literal currency or dollar text must use `\$`. Raw `~` remains a valid nonbreaking space, while backslashes and balanced braces remain TeX command and grouping syntax rather than literal-character diagnostics.

The TeX-special rule excludes raw identifier fields used for URLs, repository identifiers, and publication identifiers, plus literal content only inside complete braced arguments of `\url{...}`, `\nolinkurl{...}`, and `\path{...}`. Complete delimiter forms of `\verb`, `\verb*`, `\Verb`, and `\lstinline` are treated as verbatim and are not diagnosed, while incomplete or ambiguous literal forms and ordinary TeX command arguments require confirmation. Referenced `@string` definitions are followed recursively in the context of every consuming field; simple aliases retain the leaf applicability, command or math context that crosses a macro or concatenation boundary requires confirmation, a definition used only by excluded fields is not diagnosed, and a definition shared by prose and excluded fields is diagnosed without an automatic fix. Macro traversal is bounded by global visit and expansion-depth limits; if either limit is reached before traversal completes, an incomplete-analysis diagnostic is emitted and automatic fixes for all referenced `@string` values are disabled.

The `archive` profile is the database-ingest boundary. It preserves field spelling and order, has no required or forbidden fields, disables optional profile conventions, accepts unresolved semantics, and leaves only strict parser diagnostics blocking. It never applies fixes. General analysis and export default to `modern`, which also disables those optional convention rules. The remaining built-in validation profiles are target-oriented; deployment-specific output conventions should be expressed as custom export profiles. No URL policy offers a metadata-deleting fix.

Validation-time arXiv representations are `any`, `eprint`, `howpublished`, and `article-journal`. Field order contains valid, unique BibTeX names. Invalid regular expressions, duplicate fields, unknown rule codes, empty profile IDs, and unsupported schema versions are rejected while loading.

Parse mode is an analysis option rather than policy content: editors use tolerant mode, while registration and export use strict mode.

## Configurable field rules

Deployments can define field-value conventions without adding domain-specific Rust rules:

```toml
[[field_rules]]
code = "CUSTOM-VENUE-001"
entry_type = "article"
field = "journal"
pattern = '(?i)^restricted venue$'
message = "Choose an allowed journal."
enabled = true
severity = "error"
blocking = true
```

All eight fields are required. `entry_type` and `field` match BibTeX names case-insensitively. `pattern` uses Rust regex syntax and searches the resolved field value; use anchors for a whole-value match and `(?i)` for case-insensitive matching. The shared semantic resolver expands `@string` references and concatenation. BibTeX value delimiters are removed, but inner TeX braces and commands are preserved. Missing fields and unresolved or ambiguous values do not match; existing semantic diagnostics still describe those cases. Each matching field occurrence produces a diagnostic at its source value, with the entry type as a related location. These rules never offer fixes or rewrite source.

Codes must be unique within the policy and use `CUSTOM-` followed by nonempty, hyphen-separated segments of uppercase ASCII letters or digits. Invalid names, regexes, empty messages/patterns, duplicate codes, and unknown configuration keys are rejected even for disabled rules. Built-in codes cannot be redefined. The existing `[rules."CUSTOM-..."]` settings can override a declared field rule, and registration blocking selectors can reference its code; registration rejects selectors for undeclared codes. Severity and blocking remain independent.

The built-in policies define no field rules. To enforce a deployment convention during registration, add its definition to the deployment's `archive` policy. The CLI, Python extension, backend, and editor consume the same diagnostics. Field rules are separate from export profiles and do not introduce an adapter-specific decision path.

## Registration policy

Registration resolves one validation profile and then applies independent acceptance settings. The application default is the built-in Rust policy:

```rust
let policy = RegistrationPolicy::archive();
```

This selects validation profile `archive`, sets `minimum_severity` to `None`, allows unresolved semantics, applies no fixes, and adds no blocking-rule selectors. Severity alone therefore cannot block archival. Diagnostics already marked blocking by the `archive` validation profile are still honored; those are strict parser diagnostics. The core returns the final `accepted` decision, and adapters do not re-evaluate these fields. Deployments that intentionally require profile-gated ingest may select `modern`, `acl`, or `classical-bst`; custom export profiles never weaken the server-owned registration policy.

## Export profile

Export profiles are typed separately and include serialization-only fields such as `preprint_representation`, `field_case`, `value_delimiter`, `line_ending`, `indent`, and `trailing_comma`. The request-scoped `venue_name_style` option accepts `full` and `abbreviated` for every profile, with `full` as the default. Each profile also names an explicit `validation_profile`. The generated BibTeX is re-analyzed with that policy; an unavailable validation profile is an error rather than a skipped readiness check. Supported preprint values are:

- `misc-eprint`: `@misc`, `eprint`, and `archivePrefix`;
- `misc-howpublished`: `@misc` and `howpublished`;
- `article-journal`: `@article` and `journal`.

The validation catalog contains `archive`, `modern`, `acl`, and `classical-bst`; `archive` is reserved for ingest and is not an export profile. Export profiles with another matching ID still resolve to a separate typed value. Artifact-derived export profiles explicitly reuse the closest validation policy: `aaai`, `acm-publications`, `ieee-publications`, `ml-conferences`, and `springer-lncs` use `modern`; `lrec` uses `acl`; `eamt`, both IPSJ profiles, `jnlp-japanese`, `jsai-journal`, and `natbib-full-author-names` use `classical-bst`. `legacy-arxiv-article` also uses `modern`.

These reused validation policies are general readiness baselines rather than complete validators for each referenced BST; target-specific field and entry-type compatibility is enforced by the export profile, while the selected validation policy checks the generated document's shared syntax and semantic requirements.

Each checked-in output profile is a complete TOML document and includes user-facing catalog metadata. Field selection is configured separately from presentation order:

```toml
schema_version = "1"
profile = "team-canonical"
display_name = "Team Canonical"
description = "Team-wide BibTeX with protected titles and a compact field projection."
validation_profile = "modern"
preprint_representation = "misc-eprint"
field_case = "canonical"
case_protected_fields = ["title"]
field_order = ["title", "author", "editor", "journal", "booktitle", "series", "volume", "number", "pages", "publisher", "institution", "school", "address", "year", "doi", "eprint", "archivePrefix", "primaryClass", "url", "note"]
include_url = true

[field_selection]
allowed_fields = ["title", "author", "editor", "journal", "booktitle", "series", "volume", "number", "pages", "publisher", "institution", "school", "address", "year", "doi", "eprint", "archivePrefix", "primaryClass", "url", "note"]
excluded_fields = []
```

`field_order` controls only serialization order and never implicitly deletes a field. `field_selection.allowed_fields` is a case-insensitive allowlist applied to every generated candidate field, including structured identifiers and extra fields; omitting it allows every candidate. `field_selection.excluded_fields` is a case-insensitive denylist applied after the allowlist. Invalid names, duplicates, and fields present in both lists are rejected while loading.

`case_protected_fields` is a case-insensitive list of fields whose complete resolved value receives one additional brace group before the configured value delimiter is applied. With brace delimiters, `title = {An LLM Study}` therefore becomes `title = {{An LLM Study}}`, preventing traditional BST `change.case$` processing from lowercasing ungrouped title characters. The example profile protects `title`. Export recognizes an existing complete protection group, so repeated export does not add braces. Do not apply whole-value protection to `author` or `editor`, because a surrounding group changes BibTeX name-list semantics.

## Custom export profile example

The complete [team-canonical profile](examples/team-canonical-export-profile.json) demonstrates a deployment-specific field projection while reusing the built-in `modern` validation policy. The `profile` value is the stable ID used when the profile is added and applied. `validation_profile` must name an available validation policy; a custom export profile does not create a new validation policy implicitly.

To validate and apply the file locally without changing shared application configuration:

```python
import json
from pathlib import Path

import bibmgr_native

profile_json = Path(
    "docs/examples/team-canonical-export-profile.json"
).read_text()
profile = json.loads(
    bibmgr_native.validate_export_profile(profile_json)
)["profile"]
result = bibmgr_native.export_source(
    source,
    profile=profile["profile"],
    profile_json=json.dumps(profile),
)
print(result.source)
```

To add the same definition to the shared web-application catalog, open **Application settings**, choose **Add export profile**, copy `modern`, set the ID to `team-canonical`, apply the values from the example, and save. The equivalent API sequence below assumes `session` is already authenticated and `csrf_token` came from the login response:

```python
import json
from pathlib import Path

profile = json.loads(
    Path("docs/examples/team-canonical-export-profile.json").read_text()
)
saved = session.put(
    f"{base_url}/settings/export-profiles/team-canonical",
    headers={"X-CSRF-Token": csrf_token},
    json={"data": profile, "expected_revision": 0},
)
saved.raise_for_status()

exported = session.post(
    f"{base_url}/bibtex/export",
    json={
        "source": source,
        "profile": "team-canonical",
        "venue_name_style": "full",
    },
)
exported.raise_for_status()
print(exported.json()["source"])
```

After the `PUT`, `team-canonical` appears in `GET /bibtex/export/profiles` and in every profile selector. The profile ID in the request path, the document's `profile` field, and the export request must match exactly. Creating a profile uses `expected_revision = 0`; subsequent edits use the revision returned by the previous save.

## Application overrides

The web application's Application settings sheet adds, edits, and removes effective export profiles and venue mappings. New profiles start as a copy of the selected profile so callers receive a complete typed definition. The embedded Rust configuration remains the fallback; PostgreSQL stores only changed or added documents. Deleting a custom setting removes it from the effective catalog. **Restore Default** removes only a built-in setting's shared database override, making the definition shipped with BibMgR effective again. Unchanged forms cannot be saved, and an identical `PUT` is also treated as a no-op without a new revision or audit event. Effective writes require an authenticated session and CSRF token, compare `expected_revision`, and append an actor-attributed before/after audit event in the same transaction. A stale edit returns HTTP 409 instead of overwriting a concurrent change.

Each settings category exposes its complete paginated history. Events identify create, built-in override, update, built-in-default restoration, and custom deletion actions and show the actor, time, revision, and before/after JSON. The history includes deleted custom profiles and venue mappings.

Profile definitions use a schema-aware form. It groups identity and validation choices, field projection/order/case protection/renames, BibTeX formatting, supported entry types, and less common candidate-generation switches. Controls use the finite enum values and boolean types accepted by `ExportProfile`; field names receive inline validation. The Advanced disclosure provides canonical JSON for inspection and copying.

The form renders an unsaved draft through `POST /settings/export-profiles/preview` after a short debounce. Preview validation and export use the same Rust implementation as a saved profile plus the current effective venue registry, but the request performs no write and creates no configuration revision or audit event. Venue mappings use structured full name, abbreviation, kind, and alias fields. The backend validates profiles and the complete effective venue registry in Rust before committing them. These overrides configure the web application. The standalone CLI uses embedded profiles and registries; library callers can supply explicit configuration snapshots.

In **Venue mappings**, enter literal names under **Aliases** and Rust regular expressions under **Regex aliases**, one per line. Put `^` and `$` around a pattern to match the entire normalized name. The same patterns can be supplied as the optional `regex_aliases` array in JSON or TOML. Matching is case-insensitive and uses the same venue normalization as literal aliases, including removal of leading years. BibTeX case-protection braces remain in the text and can be matched with `\{` and `\}`.

Literal matches take priority. A pattern resolves a venue when all matching patterns point to that one venue. When patterns match multiple venues, abbreviated export keeps the original name and reports its usual missing-abbreviation warning. Saving validates pattern syntax and rejects reuse of the same pattern across different venues.

`month_format` is either `numeric` or `bibtex-macro`. `numeric` serializes a parsed month as a delimited number, while `bibtex-macro` emits a standard BibTeX month macro such as `jan` without braces or quotes; every artifact-derived profile uses `bibtex-macro` for compatibility with its target BST family.

`supported_entry_types` is a case-insensitive target entry-type allowlist. When the original non-preprint entry type appears in this list, export preserves that BST-native type instead of replacing it with the general semantic mapping; otherwise the mapped target type must itself appear in the allowlist. An empty list leaves the general mapping unrestricted.

`[field_renames]` defines case-insensitive source-to-target field names and is applied after candidate generation but before field projection. The ACL and LREC profiles use `pmid = "pubmed"`, allowing semantic PMID data to reach the `pubmed` field spelling expected by those BST families.

`include_doi`, `include_url`, and `include_extra_fields` control candidate-field generation. Export applies `[field_renames]`, projects fields through `[field_selection]`, normalizes field names, sorts the survivors, and serializes them.

During semantic export, prose text escapes raw `%`, `&`, `#`, and `_`, renders a text-mode caret as `\textasciicircum{}`, and escapes an unmatched dollar. Complete TeX math spans retain their delimiters, subscripts, superscripts, and alignment markers, while raw URL-like fields and recognized URL or verbatim command arguments retain their identifier bytes.

| Export profile | Configuration file | BST reference or role | Intended optimization |
| --- | --- | --- | --- |
| `modern` | `modern.toml` | General-purpose built-in | Modern BibTeX with structured identifiers, `eprint` metadata, and preserved supported extras |
| `acl` | `acl-publications.toml` | `acl_natbib.bst` | ACL publication fields, including DOI, renamed `pubmed`, eprint, and web metadata |
| `aaai` | `aaai-conference.toml` | `aaai2026.bst` | AAAI publication, ISBN, EID, and eprint fields without DOI or URL |
| `acm-publications` | `acm-publications.toml` | `ACM-Reference-Format.bst` | ACM identifiers, eprints, and ACM-specific publication metadata |
| `ieee-publications` | `ieee-publications.toml` | `IEEEtran.bst` and `IEEEtranS.bst` | Shared IEEE field projection for both BST styles |
| `natbib-full-author-names` | `natbib-full-author-names.toml` | `ieeenat_fullname.bst` | Author-year natbib fields with identifier fields suppressed; full-name rendering remains the BST's responsibility |
| `springer-lncs` | `springer-lncs.toml` | `splncs04.bst` | Traditional LNCS publication fields with DOI and URL metadata retained |
| `ml-conferences` | `machine-learning-conferences.toml` | `iclr2026_conference.bst`, `icml2026.bst`, and `colm2026_conference.bst` | Shared compatible projection for ICLR, ICML, and COLM fields, including DOI, URL, ISBN, ISSN, and EID |
| `lrec` | `lrec-language-resources.toml` | `lrec2026-natbib.bst` | LREC publication fields, renamed `pubmed`, and language-resource identifiers such as ISLRN and PID |
| `eamt` | `eamt-conference.toml` | `eamt26.bst` | Conservative classical publication fields supported by the EAMT style |
| `ipsj-japanese` | `information-processing-society-of-japan-japanese.toml` | `ipsjsort.bst` and `ipsjunsrt.bst` | Japanese IPSJ fields with yomi and web metadata; sorted and unsorted BST variants share one projection |
| `ipsj-english` | `information-processing-society-of-japan-english.toml` | `ipsjsort-e.bst` and `ipsjunsrt-e.bst` | English IPSJ fields with DOI and web metadata; sorted and unsorted BST variants share one projection |
| `jnlp-japanese` | `journal-of-natural-language-processing-japanese.toml` | `jnlpbbl_1.7.bst` | Japanese natural-language-processing fields with yomi, romaji, and web metadata |
| `jsai-journal` | `japanese-society-for-artificial-intelligence-journal.toml` | `jsai.bst` | JSAI journal fields with yomi metadata and identifiers suppressed to match style support |
| `classical-bst` | `classical-bst.toml` | Conservative built-in | Classical BibTeX fields with preprints represented through `howpublished` |
| `legacy-arxiv-article` | `legacy-arxiv-article.toml` | arXiv article representation | Preprints represented as `@article` with an arXiv `journal` value |

The artifact-derived profiles are field-compatible optimizations informed by the referenced BST files, not executions or complete reproductions of those styles. They preserve an original BST-native entry type when it is explicitly supported, but do not reproduce bibliography sorting, citation-label construction, author-name formatting, punctuation, or entry-type-specific conditional field formatting and suppression; those remain responsibilities of a BST processor or the target publication toolchain.

Every artifact-derived profile sets `allow_unknown_work_type = false`. An unrecognized semantic work type is exported only when its original entry type is explicitly listed in `supported_entry_types`; an unsupported original type fails export instead of being silently converted to `@misc`. The `modern` and `legacy-arxiv-article` profiles allow unrecognized work types to fall back to `@misc`.

`default` is an API alias for `modern`, and `article-journal` is an API alias for `legacy-arxiv-article`; aliases are not duplicated in the profile catalog.

## Registry validation

Startup fails with a path-aware error for:

- an unknown rule code or invalid regular expression;
- duplicate policy/profile or venue/repository IDs;
- profile inheritance cycles;
- invalid/duplicate fields in field ordering;
- alias collisions after Unicode case folding and whitespace normalization;
- malformed identifier patterns or URL templates.

Configuration errors are not returned as document diagnostics because changing the document cannot fix them.

## Deployment guidance

Check policy and registry files into source control. Pin the active profile by ID in each environment. Log the resolved profile and registry snapshot digest with registration/export operations. A production service should validate a new snapshot before atomically swapping it into use.

See [Adding a rule](adding-rules.md) and [Adding a venue](venues.md).

## Duplicate comparison and registration actions

Duplicate comparison is independent of BibTeX validation and export profiles. The Rust core builds comparison records and returns field-level evidence; the backend searches stored records and applies a server-owned action policy. It compares incoming entries both with each other and with stored references. Updates and history restores exclude the record being changed, but still check all other candidates. Original BibTeX is never rewritten or automatically merged.

Set `BIBMGR_DUPLICATE_POLICY_FILE` to a UTF-8 JSON file on the backend server. An absent file setting uses these defaults; omitted fields use the same defaults:

```json
{
  "identifier": "reject",
  "arxiv_family": "warn",
  "corroborated_title": "warn",
  "title": "warn",
  "citation_key": "warn"
}
```

Unknown fields/actions are rejected. Policies are read at server startup. Each category accepts `ignore`, `warn`, `confirm`, or `reject` in the Rust API and CLI. The database backend requires `identifier: reject` because existing DOI/exact-arXiv uniqueness constraints remain in force.

Categories are evaluated in the order above. `identifier` means a shared DOI or exact arXiv ID. `arxiv_family` ignores only the terminal version number (v1, v2, etc.); stored IDs retain their versions. Identifiers find candidates even when titles differ. Citation keys alone are warnings by default, including collisions with already-stored references. Existing validation/export rules are unchanged; this policy cannot override a rejection from the selected validation profile.

Title comparison uses NFC Unicode normalization, lowercase text, collapsed whitespace, TeX grouping, and a conservative set of presentation/accent commands. Punctuation and numbers are preserved. Unsupported commands, math, unresolved macros, and ambiguous values are not guessed: their comparison title is absent. This is exact normalized matching, not fuzzy title search.

A matching title is `corroborated_title` only when year and venue also match and either pages match or both authors and volume match. Conflicting known DOI, arXiv, date, venue, volume, issue, or page evidence prevents this classification. Missing fields are reported as missing, never as mismatches. Author comparison uses order-independent family names and given-name initials as supporting information only. Venue IDs come from semantic registry enrichment; unresolved venues use normalized names. Otherwise a title match remains `title` and is presented for review. A deployment can choose `confirm` for either title category without changing the comparison engine.

`warn` allows saving and returns `duplicate_warnings`. `confirm` initially returns HTTP 409 (`duplicate_confirmation_required`) with candidate records, field comparisons, and a `confirmation_token`. The client explicitly confirms by resubmitting the same operation with `duplicate_confirmation`. The server repeats the check under the reference-write lock; changes to the input, policy, or matched candidate source revisions invalidate the token. `reject` returns HTTP 409 (`duplicate_reference`) and cannot be overridden by a confirmation token.

Reference writes are serialized transactionally across workers to avoid concurrent duplicate inserts. The backend rejects checks exceeding 500 stored candidates; the core rejects checks exceeding 1,000 candidate pairs. It never silently drops candidates to permit registration. Split large batches when these limits are reached.
