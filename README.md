# Dodecoder

Client-side anti-forensics engine written in pure TypeScript with zero runtime dependencies and zero WebAssembly (`0 .wasm` in `src/` and `dist/`).

## Scope

| Input | Behavior | Output |
| --- | --- | --- |
| JPEG, PNG, WebP, BMP, TIFF, GIF | Full pixel decode, perturbation, and re-synthesis (animated inputs flattened to one frame) | Static RFC 9649 WebP |
| MP4, MOV | In-memory container metadata scrubbing only (no bitstream re-encoding) | MP4 / MOV |
| MP3, WAV, OGG, FLAC, AAC, M4A | Rejected (`UnsupportedMediaFormatError`, `AUDIO_UNSUPPORTED`) | None |
| MKV, WebM, other `video/*` | Rejected (`UnsupportedMediaFormatError`, `CONTAINER_UNSUPPORTED`) | None |

Video non-goals: `mdat` is untouched, so `stco`/`co64` offsets remain valid and encoder SEI payloads inside the bitstream are unchanged.

## Architecture

### Image Pipeline (`src/core/image/`, `src/core/workers/image.worker.ts`)
- Header guard (`image-header-guard.ts`): parses JPEG, PNG, WebP (`VP8`, `VP8L`, `VP8X`), GIF, BMP, and TIFF dimensions fail-closed before `createImageBitmap`.
- Single-pass decode (`bitmap-lifecycle.ts`): deterministic `ImageBitmap.close()` on success, error, or abort; proportional downscale to `1920px` max edge.
- PRNU defense (`prnu-defense.ts`): 1-level Daubechies-4 2D DWT with 5x5 subband adaptive Wiener filter, followed by Keys bicubic (`a = -0.5`) micro-affine desynchronization.
- Decontamination (`decontamination.ts`, `poisson-gaussian.ts`): Catmull-Rom micro-resampling, 3x3 median filter (WebGL with CPU `median9` fallback), YUV 4:2:0 subsampling, CSPRNG dithering, heteroscedastic Poisson-Gaussian noise, and alpha anti-steganography.
- Container emission (`icc-sanitizer.ts`): canvas WebP encode with strict RIFF chunk whitelist (`VP8 `, `VP8L`, `ALPH`, `ANIM`, `ANMF`, reconstructed `VP8X` only when needed). No `JUNK` chunks or padding.

### MP4/MOV Scrubber (`src/core/media/media-sanitizer.ts`, `src/core/workers/media.worker.ts`)
- Runs in-memory in a worker (with main-thread fallback), transferring the exact sanitized `Uint8Array` slice and zeroizing intermediate buffers in `try/finally`.
- Validates `boxSize === 0`, `boxSize === 1` (64-bit `largesize >= 16`), and invalid `2 <= boxSize < 8` across `moov`/`trak`/`mdia` and `moof`/`traf`.
- Replaces `udta`, `meta`, `ilst`, `uuid`, `cprt`, `XMP_`, `keys`, `0xA9`-prefixed atoms, residual `free`/`skip` payloads, and non-`vide`/`soun` tracks with same-size zero-filled `free` boxes.
- Zeroes `hdlr.name`, `pre_defined`, `component_manufacturer`, and `creation_time`/`modification_time` in `mvhd`, `tkhd`, and `mdhd` (v0/v1).

### Finalization, Export, and Security
- Finalizer (`src/core/forensic/finalize-output.ts`): computes `sha256`, `sanitizedName`, `sanitizedSize`, `format`, and `auditAfter` directly from the final delivered bytes.
- Inspectors (`exif-inspector.ts`, `marker-parser.ts`): non-throwing EXIF and container marker parsers.
- ZIP export (`src/core/utils/zip-export.ts`): DataView STORED writer, cascading filename deduplication before bounds check, static MS-DOS timestamp, zero extra fields, and buffer zeroization in `try/finally`.
- Browser hardening (`index.html`, `src/ui/`): strict meta CSP (no `'unsafe-inline'`, `'unsafe-eval'`, or `'wasm-unsafe-eval'`), DOM-API-only rendering, and `AbortController` queue cancellation.

## Requirements

- Node.js >= 20 (CI runs Node 22)
- npm >= 10

## Build and Commands

```bash
npm ci              # Install devDependencies (or npm install)
npm test            # Run automated verification suite (tsx --test tests/anti-forensics.test.ts)
npx tsc --noEmit    # Strict TypeScript type-check
npm run build       # Type-check and build static bundle into ./dist
npm run preview     # Serve ./dist locally (use this to verify strict CSP)
npm run dev         # Start Vite dev server (HMR conflicts with production meta CSP)
```

## Runtime Specs

| Parameter / Invariant | Value | Source |
| --- | --- | --- |
| `MAX_IMAGE_DIMENSION` | `16384` px | `src/core/image/image-header-guard.ts` |
| `MAX_IMAGE_PIXELS` | `64_000_000` | `src/core/image/image-header-guard.ts` |
| `MAX_IMAGE_EDGE` | `1920` px | `src/core/image/image-sanitizer.ts`, `src/core/workers/image.worker.ts` |
| `WEBP_QUALITY` | `0.6` (fail-closed: `WEBP_ENCODE_UNSUPPORTED`) | `src/core/image/image-sanitizer.ts`, `src/core/workers/image.worker.ts` |
| `ACTIVE_TILE_SIZE` / `DWT_TILE_HALO` | `512` / `16` px | `src/core/image/prnu-defense.ts` |
| `CALIBRATED_MAX_DELTA_LUMA` | `8.0` | `src/core/image/prnu-defense.ts` |
| `MAX_MEDIA_FILE_BYTES` | `268435456` (256 MiB) | `src/core/types.ts` |
| `DefenseLevel` | `standard`, `hardened`, `paranoid` (default `paranoid`) | `src/core/types.ts`, `src/core/pipeline.ts` |
| Output naming | `<first 32 hex chars of SHA-256>.<ext>` | `src/core/forensic/finalize-output.ts` |
| Output repeatability | Images: distinct per run (CSPRNG); MP4/MOV: deterministic | `src/core/pipeline.ts`, `src/core/media/media-sanitizer.ts` |
| ZIP bounds | Non-ZIP64 (`< 0xFFFF` entries, `< 0xFFFFFFFF` bytes), timestamp `1980-01-01 00:00:00` | `src/core/utils/zip-export.ts` |

## Deployment

Pushes to `main` trigger `.github/workflows/deploy.yml`: `npm ci`, `npm run build`, `npm test`, and publish `./dist` to the `gh-pages` branch.

## License

MIT. Copyright (c) 2026 Mochilamv & Antigravity (AI).
