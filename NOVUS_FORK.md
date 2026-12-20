# novusinc fork of quds_office_suite

Why this fork exists: Novus wants `quds_office_editor` for editing Office documents later, and it
measured the package as a PDF viewer first (see `docs/plans/encrypted-content-access.md`, phase K
and phase X, in the novusinc/novus repository). As published it holds far too much memory while
viewing a PDF, so the memory model of the PDF viewer is changed here.

**Never open a pull request against the upstream repository from this fork's work.** Changes go
into this fork.

## Branches

- `main`: the upstream repository, as forked (`quds_office_editor` 1.6.0, `quds_office_engine` 1.5.0;
  the published 1.6.1 and 1.5.1 contain a few files that upstream's git history does not have yet).
- `novus/pdf-memory-prototype`: the throwaway patch that was measured (2026-12-20): two switches
  read from the process environment, so one build can be compared with and without them.
  - `QUDS_DOWNSCALE=1`: a page's JPEG or PNG is decoded no wider than 1,600 px
    (`PdfRaster.decode`) instead of at its natural size.
  - `QUDS_EVICT=1`: the raster tile and the decoded images of every page more than one page from
    the visible ones are disposed (`RenderPdfCanvas._evictOutside`).
  It imports `dart:io` for `Platform.environment`, so **it does not build for the web**; it is a
  measurement tool, not a release. Results: the phase K *Measurements* in the novus plan.

## What is known to be wrong and not yet fixed here

- A page whose content stream ends without whitespace draws nothing (`_Lexer.next` in
  `quds_office_engine` throws `RangeError`, and `PdfFile.displayList` answers an empty list from a
  bare `catch (_)`): img2pdf's output is one.
- A display list is built for every page when a PDF is opened (`PdfFile.displayLists()`), with one
  op per character of text and raw pixels for CCITT, Flate and JBIG2 images.
- A stream over 64 MiB throws.
