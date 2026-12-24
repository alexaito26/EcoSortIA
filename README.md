# EcoSort AI

EcoSort AI is a collaborative academic prototype combining a recycling-station interface, device firmware and web software. A separate series of object-detection experiments explored automated waste classification. The experimental notebooks and checkpoints are not included here until their ownership, third-party data rights and publication suitability have been reviewed.

## Contents

- [Research motivation](#research-motivation)
- [Experimental evidence](#experimental-evidence)
- [System architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Installation](#installation)
- [Development commands](#development-commands)
- [Limitations and reproducibility](#limitations-and-reproducibility)
- [Contributions and references](#contributions-and-references)

## Research motivation

The project explores computer vision for sorting recyclable materials and integrates a station with a web application. Experiments include multiple detector configurations and an exploratory comparison using prototype-captured images.

## Experimental evidence

A training notebook for Model 2 records YOLOv8s and 4,776 validation images. The [evidence summary](experiments/evidence.md) identifies the source artifacts by SHA-256 and reports their limitations. One training output reports mAP@0.50 of 0.869 and mAP@0.50:0.95 of 0.838; a later output in the same notebook reports different values. These are recorded experimental observations, not independent test estimates. The local Model 2 checkpoint stores 0.86941 and 0.83851 for the training-time metrics. A later validation in the notebook, configured with confidence 0.25 and IoU 0.6, reported precision 0.830, recall 0.805, mAP@0.50 0.804 and mAP@0.50:0.95 0.779. These are separate evaluations with different settings. Another run reports a different validation set size. Cross-model comparisons require matching data splits and protocols.

A separate notebook compares the highest-confidence predicted class against manually assigned image labels on 30 images. It records 13, 14, 14 and 12 correct results for Models 1–4, respectively. Model 2 therefore achieved 14/30 on that small set, as did Model 3. The exact-string comparison is affected by the different class vocabularies used by the models. This is image-level agreement under that script, not object-detection mAP, and it does not establish statistical generalisation or a causal explanation. The difference from validation performance is consistent with possible domain shift but requires a controlled investigation.

## System architecture

```mermaid
flowchart LR
    Device[Station firmware] --> Cloud[Supabase services]
    Simulator[Device simulator] --> Cloud
    Web[Next.js web application] <--> Cloud
```

See [the project documentation](docs/) for device integration and deployment details. The detector training notebooks are separate from the tracked monorepo; this diagram does not imply that the detector is deployed in the current firmware. A separate local prototype backend loads a checkpoint with the same SHA-256 as the local Model 2 checkpoint, while a project report identifies Model 2 as the selected model.

## Technology stack

The monorepo uses pnpm and Turborepo. The web application uses Next.js, TypeScript and Tailwind CSS, with a progressive web app manifest and service worker. Supabase provides database, authentication, realtime and Edge Function components. Device code includes ESP32 firmware and a Node.js simulator. Deployment configuration for the web application is described in the [deployment guide](docs/deployment.md).

## Repository structure

- `apps/web/`: Next.js application.
- `packages/shared/`: shared TypeScript packages.
- `supabase/`: migrations and server functions.
- `firmware/`: device firmware, including the ESP32 control application. See [firmware documentation](docs/firmware.md).
- `scripts/`: development and device-simulation tools.
- `docs/`: integration and deployment notes.

## Installation

Requirements: Node.js 24 or later (see `.nvmrc`), pnpm 11 and a configured Supabase environment. Review [deployment instructions](docs/deployment.md) and existing migrations before connecting a project.

```bash
pnpm install
# Copy .env.example to apps/web/.env.local and configure local values
pnpm dev
```

## Development commands

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Run development tasks. |
| `pnpm build` | Build packages and applications. |
| `pnpm lint` | Run configured lint tasks. |
| `pnpm typecheck` | Run configured TypeScript checks. |
| `pnpm test` | Run configured tests. |
| `pnpm format` | Format supported files with Prettier. |

These commands require installed dependencies and appropriate configuration. Firmware setup is documented under `firmware/` and `docs/`.

## Limitations and reproducibility

The local notebooks reference Google Drive paths and unpinned installations, and the original datasets, labels and checkpoints have not been reviewed for release. Their provenance, licences, split design, class balance and potential label leakage require investigation. One exploratory preprocessing notebook describes automatic boxes and fallback full-image boxes; whether these were used for every run is unresolved. The 30-image evaluation is small and lacks an independently documented sampling protocol. Future work should establish a fixed held-out test set, reconcile checkpoints and metrics, and assess performance under varied station conditions.

## Contributions and references

EcoSort AI is a collaborative academic project originally maintained in [alexaito26/EcoSortIA](https://github.com/alexaito26/EcoSortIA). Sury Delgado contributed to AI model development, including training and comparing object-detection models. The web application, device firmware, cloud integration and other project work reflect contributions from the wider team. The complete contributor list and individual roles remain to be confirmed before publication. The experiments use [Ultralytics YOLO](https://docs.ultralytics.com/); the web application uses [Next.js](https://nextjs.org/docs) and [Supabase](https://supabase.com/docs). Dataset citations and third-party licence information remain to be verified.
