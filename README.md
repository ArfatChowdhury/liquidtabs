# liquidtabs

A high-performance React Native UI library for fluid, animated tab components — built on top of [Skia](https://skia.org/) via [`@shopify/react-native-skia`](https://github.com/Shopify/react-native-skia).

---

## Overview

`liquidtabs` leverages the Skia 2D graphics engine to render smooth, GPU-accelerated tab animations in React Native apps. It is based on the `react-native-skia` monorepo and extends it with custom tab UI components.

---

## Monorepo Structure

```
.
├── apps/
│   ├── example/        # Example React Native app (iOS & Android)
│   ├── docs/           # Documentation site
│   ├── headless/       # Headless test runner
│   ├── remotion/       # Remotion video rendering app
│   └── web-app/        # Web demo
├── packages/
│   └── skia/           # Core @shopify/react-native-skia package
├── externals/          # Native Skia / Dawn prebuilt binaries
├── turbo.json          # Turborepo config
└── package.json
```

---

## Prerequisites

| Tool | Version |
|---|---|
| Node.js | v18+ |
| Yarn | v3.6.4 (via Corepack) |
| React Native | 0.73+ |
| Xcode | 14+ (iOS) |
| Android Studio | Hedgehog+ (Android) |

---

## Getting Started

### Install dependencies

```bash
corepack enable
yarn install
```

### Run the example app

```bash
# iOS
cd apps/example
yarn pod:install
yarn ios

# Android
cd apps/example
yarn android
```

### Run all builds via Turborepo

```bash
yarn build
```

---

## Installation (as a library)

```bash
yarn add @shopify/react-native-skia
```

For full installation instructions including native setup, see the [official docs](https://shopify.github.io/react-native-skia/docs/getting-started/installation/).

---

## Skia Backends

| Backend | Status | Notes |
|---|---|---|
| **Ganesh** | ✅ Default | Stable, production-ready |
| **Graphite** | ⚠️ Experimental | `@next` channel, Android API 26+ |

To use Graphite:

```bash
yarn add @shopify/react-native-skia@next
```

---

## Scripts

| Command | Description |
|---|---|
| `yarn lint` | Run linter across all packages |
| `yarn tsc` | TypeScript type-check |
| `yarn test` | Run tests |
| `yarn build` | Build all packages |
| `yarn build:android` | Build Android native |
| `yarn build:ios` | Build iOS native |

---

## Tech Stack

- **React Native** — Cross-platform mobile framework
- **Skia** — Google's 2D graphics engine (powers Chrome, Flutter, Android)
- **Turborepo** — Monorepo build system
- **Yarn Workspaces** — Package management
- **TypeScript** — Type-safe development

---

## Contributing

See [CONTRIBUTING.md](packages/skia/CONTRIBUTING.md) for build and contribution guidelines.

---

## License

MIT — see [LICENSE.md](LICENSE.md)
