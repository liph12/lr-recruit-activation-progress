# Graph Report - lr-recruit-activation-progress  (2026-11-03)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 293 nodes · 559 edges · 14 communities (12 shown, 2 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `dbf0682d`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12

## God Nodes (most connected - your core abstractions)
1. `useAppProvider()` - 33 edges
2. `@mui/material` - 26 edges
3. `react` - 23 edges
4. `compilerOptions` - 20 edges
5. `compilerOptions` - 18 edges
6. `@mui/icons-material` - 18 edges
7. `GetStarted()` - 12 edges
8. `react-router-dom` - 12 edges
9. `useExternalAxios()` - 11 edges
10. `Exam()` - 11 edges

## Surprising Connections (you probably didn't know these)
- `Answer` --references--> `ChoiceValue`  [EXTRACTED]
  src/pages/Exam.tsx → src/types/course.ts
- `Result` --references--> `ChoiceValue`  [EXTRACTED]
  src/pages/Exam.tsx → src/types/course.ts
- `YoutubeEmbedWebinar()` --calls--> `useAxios()`  [EXTRACTED]
  src/components/utils/YoutubeEmbededWebiner.tsx → src/hooks/useAxios.ts
- `AccountDefault()` --calls--> `DownloadFIRECertButton()`  [EXTRACTED]
  src/pages/AccountDefault.tsx → src/components/DownloadFIRECertificateButton.tsx
- `AccountDefault()` --calls--> `StyledButton()`  [EXTRACTED]
  src/pages/AccountDefault.tsx → src/components/utils/StyledButton.tsx

## Import Cycles
- None detected.

## Communities (14 total, 2 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.07
Nodes (40): NavbarLayout(), YoutubeEmbedWebinar(), AccountDefault(), BackToLogin(), GetStarted(), LOGOS, logoSlideIn, logoSlideOut (+32 more)

### Community 1 - "Community 1"
Cohesion: 0.07
Nodes (30): name, private, scripts, build, dev, lint, preview, type (+22 more)

### Community 2 - "Community 2"
Cohesion: 0.13
Nodes (23): axios, canvas-confetti, react, ExamResult, ExamResultModal(), Props, fadeIn, GlobalLoader() (+15 more)

### Community 3 - "Community 3"
Cohesion: 0.14
Nodes (18): @mui/material, react-router-dom, App(), MainLayout(), TrainingNavbarLayout(), StyledButton(), CustomTextFieldProps, ExternalUser (+10 more)

### Community 4 - "Community 4"
Cohesion: 0.11
Nodes (22): fadeIn, PageLoader(), spin, PresentationPDF(), Course(), fadeInUp, OutletContextProps, shimmer (+14 more)

### Community 5 - "Community 5"
Cohesion: 0.11
Nodes (23): accentLineSx, AnimatedTitle(), AnswerSubmit, ctaButtonBaseSx, fadeInUp, gradientTitleSx, LandingScreen(), LandingScreenProps (+15 more)

### Community 6 - "Community 6"
Cohesion: 0.09
Nodes (21): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, jsx, lib, module, moduleDetection, moduleResolution (+13 more)

### Community 7 - "Community 7"
Cohesion: 0.10
Nodes (19): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, moduleResolution, noEmit (+11 more)

### Community 8 - "Community 8"
Cohesion: 0.13
Nodes (13): @mui/icons-material, react-pdf, DownloadFIRECertButton(), popIn, Props, spin, State, PDFLoadSuccess (+5 more)

### Community 9 - "Community 9"
Cohesion: 0.12
Nodes (16): dependencies, axios, canvas-confetti, @emotion/react, @emotion/styled, @mui/icons-material, @mui/material, @mui/styled-engine-sc (+8 more)

### Community 10 - "Community 10"
Cohesion: 0.14
Nodes (14): devDependencies, eslint, @eslint/js, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, @types/canvas-confetti, @types/node (+6 more)

### Community 11 - "Community 11"
Cohesion: 0.18
Nodes (10): Confirmation, CropModal(), CropModalProps, fadeInUp, LOGOS, logoSlideIn, logoSlideOut, shimmer (+2 more)

## Knowledge Gaps
- **12 isolated node(s):** `@emotion/react`, `@emotion/styled`, `@mui/styled-engine-sc`, `pdfjs-dist`, `react-hot-toast` (+7 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 185 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `@mui/material` connect `Community 3` to `Community 0`, `Community 1`, `Community 2`, `Community 4`, `Community 5`, `Community 8`, `Community 11`?**
  _High betweenness centrality (0.144) - this node is a cross-community bridge._
- **What connects `@emotion/react`, `@emotion/styled`, `@mui/styled-engine-sc` to the rest of the system?**
  _12 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.07397959183673469 - nodes in this community are weakly interconnected._
- **Why does `react` connect `Community 2` to `Community 0`, `Community 1`, `Community 3`, `Community 4`, `Community 5`, `Community 8`, `Community 11`?**
  _High betweenness centrality (0.119) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.07196969696969698 - nodes in this community are weakly interconnected._
- **Why does `@mui/icons-material` connect `Community 8` to `Community 0`, `Community 1`, `Community 2`, `Community 3`, `Community 4`, `Community 5`, `Community 11`?**
  _High betweenness centrality (0.084) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.12561576354679804 - nodes in this community are weakly interconnected._