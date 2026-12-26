# ZipEntryReceipt

[配布ZIPをダウンロード](./ZipEntryReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline ZIP duplicate-member migration planner and replay receipt** · Python 3.10+ standard library · MIT · no network or paid service.

日本語（配布ZIP内: `README.ja.md`） · Verification and sources（配布ZIP内: `VALIDATION.md`）

## Problem

A ZIP may legally be read as an ordered sequence of entries even when several use the same name. In the tested CPython runtime, `ZipFile.read("manifest.txt")` resolves the last such entry. Reading a particular `ZipInfo` from `infolist()` instead obtains that exact entry. Info-ZIP `unzip -p archive.zip manifest.txt` concatenates every matching entry, in order, in the tested ordinary profile. A migration preserving only the name lookup can change the older entry, the number of versions, their boundaries or their combined stream.

The planner receives old members, candidate slots, approved choices and explicit consumer observations. It finds the fewest changed candidate slots restoring all required old observations and protecting declared candidate observations. Among equally small repairs it minimizes the number of changed declared observations relative to the candidate, then the choice-index tuple. It writes actual, newly created, replayable ZIPs; it never extracts their members or changes your source ZIP.

## Quick start

From the extracted folder, with fresh output paths:

    python -B zip_entry.py plan examples/01-last-winner-and-protected-earlier.json --out receipt.json --export reviewed
    python -B zip_entry.py check examples/01-last-winner-and-protected-earlier.json receipt.json
    python -B reviewed/replay.py observe reviewed/selected.zip reviewed/views.json
    python -B reviewed/replay.py inventory reviewed/selected.zip
    python -B reviewed/replay.py write reviewed/members.json regenerated.zip

Example 01: the old manifest entries contain `old` then `new`. The draft contains `old` then `later`. Restoring the last-entry consumer to `new` while keeping the candidate first-entry consumer at `old` requires only slot 1 (zero-based). The all-versions view reports the change. `reviewed/` contains old, candidate and selected ZIPs, selected member records, views and observations, plus the standalone replay script. A generated ZIP can be reopened directly with standard Python or inspected with Info-ZIP:

    unzip -p reviewed/selected.zip manifest.txt

Its stdout is `oldnew`, while `zipfile.ZipFile(...).read("manifest.txt")` yields only `new`. This is a provenance/compatibility distinction, not an error merely because a name repeats. Review the selected archive before adapting the real migration.

## Contract

A small complete JSON example:

    {
      "version": 1,
      "old": [
        {"name":"x","data":"61","comment":"","method":"store","time":[2026,1,1,0,0,0]}
      ],
      "slots": [
        [null, {"name":"x","data":"61","comment":"","method":"store","time":[2026,1,1,0,0,0]}]
      ],
      "views": [
        {"id":"lookup","kind":"last","name":"x","project":"data","target":"old"},
        {"id":"sequence","kind":"names","target":"soft"}
      ]
    }

- Members are ordered and can contain duplicate names. The name is a case-sensitive relative ASCII path (segments 1–32 characters, first character ASCII alphanumeric or underscore, then alphanumeric/underscore/dot/hyphen; overall ≤120 chars). Data and member comment are lowercase, even-length hexadecimal bytes; empty string denotes zero bytes. Method is `store` or `deflate`. Time is valid DOS-range date/time [year,month,day,hour,minute,second], 1980–2107, even seconds.
- A slot contains 1–5 distinct whole-member choices (or null). Choice 0 is the candidate. A chosen null omits that slot; later members retain relative order but physical archive indices shift. Other choices may change name, bytes, comment, method or time. To insert/reorder use explicitly authorized entry choices in the needed slots. The tool does not invent choices or equate same-named entries.
- A view has unique ID, kind, target and kind-specific fields. `names` returns ordered member names. `count` counts a name. `concat` returns hexadecimal concatenation of all matching payloads, or null when absent. `first`, `last`, `versions` take name and project. First and last are single-entry views; versions is an ordered list. `index` takes a zero-based physical index and project. Absent single entry/index returns null; absent list returns []; count 0. Present empty data is "". 
- Projects: `data`, `name`, `method`, `comment`, `time`, `size`, `crc32` (8 lower-hex digits), or `record` (all seven). Full records include exact data; CRC-only equality does not prove content equality. A concatenated stream preserves bytes but does not preserve entry boundaries; use versions or names where needed.
- Target `old` must match the old layout. Target `candidate` must match draft choices 0. Target `soft` is reported and counted in the second-level objective, but may change. Observations not listed are not protected. At least one hard observation is required. The case-sensitive name is a consumer key, not an extraction destination.
- Limits: ≤64 old entries/slots, ≤1024 data bytes and 128 comment bytes per entry, ≤60 observations, 2 MB input/receipt/archive size; unique JSON keys, no nonfinite constants, strict fields; max evaluation cap 20,000, default 20,000. Max choices per slot 5. Time is timezone-free DOS metadata.

## Result and proof

`match` (zero edits) and `repair` are exit 0. `hold_infeasible` means all permitted combinations were exhausted; `hold_cap` means the cap stopped proof, including stopping within a successful depth, and both return 3. No selected members, archive hash, or export directory on hold. Malformed or unsupported input, mismatch, existing destination and I/O failure return 2.

Candidate counts as one evaluation. Search enumerates all permitted choices at each changed-slot count until the first feasible depth is completely examined. It ranks that entire depth by observation changes and lexicographic choice indices. A winner observed before cap is not certified unless its depth completes. Every evaluated layout is rendered as a new in-memory ZIP, and the pure model and index-aware native ZIP reading must agree; otherwise no certified result. `check` reruns the whole bounded plan and compares the canonical receipt, including runtime and selected ZIP SHA-256. The score is slot count, then declared changed-view count; neither is byte size, extraction safety, or semantic equivalence for unknown consumers.

The receipt includes old/candidate members, old/candidate/selected observations, hard target values, edits, changed-view IDs, nominal search count, evaluation count, cap and canonical contract hash. Export writes fresh output paths only; a filesystem failure during writing may leave a partial new directory. Treat only a successful completion with matching receipt/hash as complete. Do not reuse partial outputs.

## Import a reviewed archive inventory

    python -B zip_native.py inventory trusted-small.zip > reviewed-members.json

Read only a trusted, small, ordinary, regular-file-only ZIP; paste the ordered member array into the contract after review. This command checks each entry through its actual `ZipInfo` object, including duplicates; it never extracts files. It rejects unsupported extra fields, encrypted/other flags (except UTF-8 name bit), unsupported compression, unsafe or non-ASCII names, directory and symlink modes, global archive comments and oversized entries or archive. This is not a general hostile-archive validator, signature check, or forensic preservation tool. Do not use it for untrusted files.

The CPython 3.12 implementation of `testzip()` in this environment calls `open(zinfo.filename)` while iterating metadata, so duplicate-name checking may revisit the last entry instead of earlier ones; the known version-dependent issue is linked in VALIDATION. This tool individually reads every physical entry by its metadata object. We did not rely on `testzip()` for duplicate-member archive verification.

## Reproduction and limitations

    python -B tests/oracle.py
    python -B tests/matrix.py
    python -B tests/release.py

The product needs Python stdlib only; dense/release tests additionally require installed Info-ZIP `unzip` (no install by this package). Verification used CPython 3.12.16 and Debian Info-ZIP 6.00. The `concat` observation is modeled by ordered ZIP entry reads and independently tested against actual `unzip -p` on synthetic files. In this version, a missing name in a nonempty archive yields exit 11; an empty archive yields exit 1; present zero-length entry yields exit 0 with empty stdout. Other ZIP readers, extraction collision policies, wildcard matching, archives with overlapping local headers, ZIP64, split archives, encrypted entries, extra fields, external permissions, actual file-system names, compression size, archive signatures, raw container-byte equivalence, and unlisted consumers are outside scope. The export normalizes metadata to an ordinary regular file and deterministic specified date/time; compressed representation may vary with runtime. No executable payload is run or archive member extracted. Market demand and cross-platform consumer parity have not been established.
