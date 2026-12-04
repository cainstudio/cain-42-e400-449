# E448-R design pilot — NOT PUBLISHED

**Status: withheld. This is a design failure, not a result.**

The question was whether one governed memory makes a colony converge (high coverage, high
proposal concentration). The pilot ran both salts and all three arms, but the design saturated:

- Every arm filled the same 96-slot library (96 proposals, 96 accepted).
- Coverage: ISOLATED 0.208 / 0.292, SHARED 0.250 / 0.375, SHARED_EXPLORE 0.500 / 0.375.
- Concentration: SHARED ~= ISOLATED (0.161 vs 0.155; 0.222 vs 0.162).
- SHARED_EXPLORE raised concentration rather than lowering it in the primary salt.

Because all proposals are accepted, the memory changes *which* macros are proposed but not
whether the budget is spent; the arms are too similar to test convergence. Publishing this would
be a misleading negative, so it is withheld. A corrected design needs a binding budget (fewer
proposals than slots) and a sealed endpoint that is not membership of a saturated library.

See `artifacts/e448r/E448R_RUN_REPORT.json` for the raw pilot; it is not sealed, not on any
homepage, and not cited as evidence.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**
