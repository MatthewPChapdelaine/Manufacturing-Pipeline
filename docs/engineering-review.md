# Engineering review and release

The reviewer confirms that the model and requirements are sufficiently defined for the intended application and supplier quote. A successful upload or automated DFM result does not replace engineering review.

## Review checklist

- [ ] Part name, work-order ID, revision, and units are unambiguous.
- [ ] Native CAD and manufacturing exports correspond to the same revision.
- [ ] Geometry is manifold/valid for the intended process; unsupported features are identified.
- [ ] Critical dimensions, datums, fits, and tolerances are called out on a controlled drawing or equivalent specification.
- [ ] Material grade and process are selected for the actual load, temperature, environment, and service life.
- [ ] Orientation, layer direction, supports, wall/perimeter strategy, infill, and post-processing are discussed where relevant.
- [ ] Quantity, color/finish, inserts, threads, and any assembly requirements are defined.
- [ ] Acceptance criteria and inspection method are realistic and written down.
- [ ] Risks are assessed, including brittle failure, creep, anisotropy, heat, chemicals, moisture, and outdoor exposure as applicable.
- [ ] File sharing is approved for the supplier and design classification.

## Releasing files

Maintain a read-only release set under `03-released/`. Include source CAD where appropriate, neutral manufacturing file(s), drawing, and a short release manifest listing filenames, revision, units, and date. Remove obsolete or ambiguous files from the supplier upload package.

The source note suggests 3–4 perimeters and 20–40% gyroid or cubic infill for some load-bearing FDM parts. These are not universal design values. Confirm the right construction with the engineer and supplier for the specific geometry, process, loads, and failure consequences.
