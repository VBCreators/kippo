kippo/
├── apps/
│   └── mobile/                     # React Native + Expo application
│       ├── app/                    # Expo Router screens
│       ├── src/
│       │   ├── components/
│       │   ├── hooks/
│       │   └── services/
│       ├── package.json
│       ├── app.json
│       └── tsconfig.json
│
├── crates/                         # Rust workspace (Cargo)
│   ├── mobile-core/                # Shared Rust core (business logic)
│   │   ├── src/
│   │   ├── Cargo.toml
│   │   └── build.rs
│   └── mobile-bindings/            # uniffi-bindgen-react-native setup
│
│ 
├── backend/                        # Rust backend server
│   ├── src/
│   ├── Cargo.toml
│   └── build.rs
│
├── tools/                          # Build scripts, CI helpers, justfile
├── docs/
├── .gitignore
├── Cargo.toml                      # Virtual Cargo workspace manifest
├── pnpm-workspace.yaml             # pnpm workspace configuration
├── package.json                    # Root JS package (scripts, devDeps)
└── turbo.json                      # (Optional) Turborepo pipeline config
