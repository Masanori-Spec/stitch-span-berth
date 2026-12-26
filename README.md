# StitchSpanBerth

[配布ZIPをダウンロード](./StitchSpanBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline authoring/preflight tool for **piecewise-linear PDF axial gradients**. It
creates a source PDF and two mathematically equivalent alternatives from a
small explicit JSON recipe. Redundant child-function boundaries can be removed;
hard color jumps, slope changes, and protected stops stay. Reversed versions
of the same ramp share a canonical Type 2 child object.

日本語（配布ZIP内: `README.ja.md`） · Overview（配布ZIP内: `overview.pdf`） · Primary sources（配布ZIP内: `SOURCES.md`）

## Why this exists

A designer exporting multiple gradient panels with proportional subintervals
can accumulate redundant PDF stitching functions. A simple stop deduplication
would erase discontinuities, and comparing only nominal C0/C1 misses the
effect of nontrivial Encode values. This tool operates on an explicit bounded
recipe, computes exact effective colors, leaves page geometry unchanged, and
gives an auditable per-boundary decision. It is not a general PDF editor,
gradient designer replacement, or claim of a new algorithm.

## Quick start

Python 3.10+ (standard library only for authoring). No network or account.
From the extracted project directory:

```sh
python3 stitchspan.py release-data/examples/case-00.json my-output
```

Choose an unused output directory. The bundled example has four PDF pages.
Open my-output/source.pdf, optimized.pdf and keep-partitions.pdf in your PDF
viewer. Inspect report.json for source/output counts, per-boundary reasons,
byte lengths and SHA-256. Exit 0 means exact-function profile accepted, not
proof that any renderer produces identical pixels. Exit 2 means HOLD (no new
output for invalid input or a pre-existing destination); environmental write
failure may leave a partial output directory, which should not be used.

### Optional native visual gate

For reviewed generated files only. Requires installed Poppler pdftoppm,
Ghostscript gs, Python Pillow, NumPy, PyMuPDF. Verification uses these as
external tools; none are bundled. Do not use untrusted PDFs.

```sh
python3 review_render.py my-output
python3 review_render.py my-output --engine poppler --dpi 144 --max-channel 1
```

The review command first verifies each PDF against its report's SHA-256 and
size, rasterizes each selected variant through the chosen real PDF engine(s),
and compares all rendered 8-bit RGB pixels. Default is all engines, 144 dpi,
and maximum channel difference **zero**. Explicitly pass a higher tolerance
only when the output workflow permits it. It prints each variant's status,
counts, maximum channel delta, affected page count and summary as JSON.
Exit 0: both candidates meet the requested limit; 3: at least one differs beyond
it, with per-variant verdicts; 2: review could not complete. Native comparison
does not automatically select or overwrite a deliverable. For color-critical
output keep the source (or review a candidate in the exact production engine).

## Recipe contract

JSON object has exactly profile = "stitchspan-1", pages (1..8). Each page:

- name: unique ASCII identifier, letters first, at most 48 chars; subsequent
  letters/digits/underscore/hyphen.
- axis: horizontal, reverse, vertical or diagonal; fixed coordinates on a
  384 x 80 pt page. Dark opaque backdrop and a fixed rectangular clipping
  region; /Extend is kept exactly per page.
- extend: two Boolean values.
- bounds: n-1 strictly increasing interior decimal strings in (0,1).
- protected: unique one-based internal boundary indices (e.g. 2 protects
  bounds[1]). Endpoints retained implicitly.
- spans: n=1..64. Each has exactly c0, c1 (RGB triplets) and encode (two values).
  All numbers encoded as **strings**, [0,1], up to six fractional digits.
  No exponent notation; no floating-point tolerance. Encode may increase,
  decrease, or be equal. All numbers finite and precisely parsed.

```json
{
  "profile": "stitchspan-1",
  "pages": [{
    "name": "two-halves",
    "axis": "horizontal",
    "extend": [true, true],
    "bounds": ["0.5"],
    "protected": [],
    "spans": [
      {"c0":["0","0.25","1"],"c1":["1","0.75","0"],"encode":["0","0.5"]},
      {"c0":["1","0.75","0"],"c1":["0","0.25","1"],"encode":["0.5","0"]}
    ]
  }]
}
```

The sample has a single affine ramp; adding 1 to protected preserves the seam.
See case-00 for a discontinuity and other examples for vertical/reverse axes,
diagonal axes, unequal widths, restricted and equal Encode, and extension
flags. JSON duplicate keys, zero-width intervals, unknown fields, invalid
colors/encodes, invalid locks and pre-existing destinations fail closed.

## Method and evidence

For interval [a,b] and child parameters C0,C1,e0,e1, effective endpoint
colors are L=C0+e0(C1-C0), R=C0+e1(C1-C0).
The interior function is L+(t-a)(R-L)/(b-a). All operations use Fraction.
A boundary is removable exactly when the adjacent limiting RGB vectors are
equal, their slope vectors are equal, and the boundary is unprotected.
A different slope or jump cannot be contained in a single affine interval;
retaining every necessary boundary achieves the minimum number of contiguous
affine intervals in this restricted representation. Interior-boundary values
follow the right interval. The final endpoint uses the last child. Tests
compare both one-sided limits at every union boundary and midpoint of every
union interval, which proves piecewise-affine equality in the profile.

Each emitted interval is normalized to its exact effective endpoints and
canonical lexicographic color ordering, choosing /Encode [0 1] or [1 0].
Exact identical endpoint pairs are interned across this document. This is a
minimum child-object count for that chosen partition **within this canonical
endpoint/reversal family**, not a global PDF-size optimum across alternate
functions or subdivisions. Source PDF is an intentionally explicit unshared
authored baseline; reductions are not a benchmark against an optimized
commercial exporter. Optimized PDF removes redundant boundaries.
Keep-partitions retains all original boundaries, still normalizes and shares
child functions. Neither candidate changes page axis, /Extend, content,
clipping, or backdrop, and neither is guaranteed raster-identical.

### Verification

- 31 direct CLI launches: 28 accepted, 3 HOLD. 52 pages, 442→211 spans; 102
  hard stops and 63 protected boundaries kept. Unique emitted child objects:
  442 source, 172 optimized, 361 keep-partitions.
- Aggregate authored PDF bytes 95,126→58,975 (38.0% reduction); keep-partitions
  87,167 bytes. These are uncompressed synthetic PDFs, not real-world estimates.
- Independent 671 real CLI cases, 11,925 exhaustive cut subsets, 2,732
  candidate intervals on the shipped fixtures, and 14,854 exact comparisons.
  Independent parser checks emitted PDF xref offsets, child graphs, effective
  endpoint/midpoint values, sharing and page geometry. Additional malformed
  profile and wrong-function tests are reported in oracle.json.
- Native 144 dpi: 6,389,760 RGB pixel locations (52 pages) per engine and
  candidate. Optimized vs source: Poppler 26.05.0 changed 4,813 positions in
  9/28 documents; Ghostscript 10.05.1 changed 478,679 in 18/28; MuPDF 1.26.6
  changed 123,770 in 11/28. All max per-channel difference 1/255, none over 1.
  Keep-partitions: Poppler 2,336, GS 0, MuPDF 104,150 positions; max ≤1.
  These are per-engine within-engine comparisons, not cross-engine identity.
  A reversed Encode negative changes over 80,000 positions by more than 32
  levels in each engine and max 191–192. Additional demo at 72 dpi.
- See release-data/oracle.json, native/native.json, native/native-comparison.png,
  demo-review-exact.json and demo-review-1.json. The default strict visual
  review correctly refuses unconditional acceptance on the demo under GS.

```sh
bash tests/verify_release.sh fresh-verification
```

This script runs fixture authoring, all tests, the real renderer gate and
compares the regenerated files; exact native-byte replay is version-specific.
No external downloads are performed.

## Intentional limits

New recipe-authored PDF 1.4, axial ShadingType 2 DeviceRGB, stitching
FunctionType 3 with child FunctionType 2, Domain [0 1], N=1, no Range clipping.
No arbitrary existing PDF import or editing, radial/mesh shading, arbitrary
domain, ICC/spot/CMYK, alpha/transparency, patterns, nonlinear functions,
nested stitching, repeated/equal bounds, arbitrary page geometry, color-managed
print matching, printer/Acrobat verification, OCR, or PDF/A conformance claim.
Exact real-valued equivalence is not an assurance of finite-precision viewer,
display, print, ICC workflow, or future version equality. Never infer a
production print guarantee from these synthetic tests.

MIT for original code, docs and synthetic assets. Third-party programs are
not included and keep their own licenses.
