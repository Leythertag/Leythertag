### Hi, I'm Leyth 👋

I do **security research on open-source software.** I find memory-safety bugs in widely-used
C/C++ libraries — through **manual source-code auditing** and **coverage-guided fuzzing** — then
write and submit the fixes upstream.

- 🔬 **Focus:** memory-corruption vulnerabilities — stack/heap buffer overflows, out-of-bounds
  reads/writes, and integer overflows in file-format and network parsers.
- 🛠️ **How:** manual review of hand-written parsers; `libFuzzer` + AddressSanitizer/UBSan with a
  self-built coverage-guided fuzzing farm; `clang`, DICOM/C++ internals.
- ✅ **Discipline:** every fix is validated by recompiling the patched code under AddressSanitizer —
  the crash is gone, valid inputs still parse — and reported via responsible disclosure.

> 🤖 **AI-assisted:** I work with Claude (Anthropic) to audit code and draft fixes; findings are
> validated under AddressSanitizer and reported responsibly. Commits reflect the co-authorship.

#### Selected findings

| Project | Where it runs | Bug | Status |
|---|---|---|---|
| **TagLib** | KDE audio-metadata library (Amarok, Clementine, many music apps) | Signed-integer-overflow (UB) in the Shorten decoder | ✅ **Fix merged** — [#1496](https://github.com/taglib/taglib/pull/1496) |
| **GDCM** | Grassroots DICOM — medical imaging (used by ITK) | **Remotely-triggerable stack buffer overflow** in the DICOM network (ACSE) stack | 🔎 Disclosed, fix under review — [#260](https://github.com/malaterre/GDCM/pull/260) |
| **GDCM** | " | Heap OOB **write** via CSA-header integer overflow | 🔎 Under review — [#255](https://github.com/malaterre/GDCM/pull/255) |
| **GDCM** | " | OOB **write** in incomplete-palette LookupTable | 🔎 Under review — [#257](https://github.com/malaterre/GDCM/pull/257) |
| **GDCM** | " | OOB **reads** in JPEG2000, SegmentedPalette, PDBHeader & CharLS parsers | 🔎 Under review — [#256](https://github.com/malaterre/GDCM/pull/256) · [#258](https://github.com/malaterre/GDCM/pull/258) · [#259](https://github.com/malaterre/GDCM/pull/259) · [#253](https://github.com/malaterre/GDCM/pull/253) |

#### Also
- 🚀 Contributed to a **NASA Space Apps** hackathon project (merged).

<sub>Found via manual source-code audit (GDCM) and libFuzzer + AddressSanitizer (TagLib). All reported responsibly; fix PRs linked above.</sub>
