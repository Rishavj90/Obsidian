# `anchor init <name>`

> Based on Anchor 0.30+ behavior. Exact generated files and defaults vary slightly between versions, so check `anchor init --help` for your installed version.

---

## 1. What it does

`anchor init <name>` scaffolds a new Anchor workspace for Solana program development. It:

- Creates a project directory named `<name>`
- Generates a Rust program skeleton
- Generates a workspace config (`Anchor.toml`)
- Generates a TypeScript test setup
- Initializes a git repository
- Installs JS dependencies

```bash
anchor init my_project
cd my_project
```

---

## 2. High-level flow

```mermaid
flowchart TD
    A[anchor init name] --> B[Validate name and flags]
    B --> C[Create directory]
    C --> D[Write config and workspace files]
    D --> E[Generate program source]
    E --> F[Generate tests and migrations]
    F --> G[Install JS dependencies]
    G --> H[git init]
    H --> I[Project ready]
```

---

## 3. Detailed execution flow

```mermaid
flowchart TD
    Start([Run: anchor init name]) --> CheckDir{Directory<br/>already exists?}
    CheckDir -- Yes --> Err1[/Error: workspace directory exists/]
    CheckDir -- No --> Normalize[Normalize name<br/>to snake_case for crate<br/>and PascalCase for types]

    Normalize --> MkDir[Create project root dir]
    MkDir --> Tmpl{Template flag?}

    Tmpl -- single --> SingleLib[Write programs/name/src/lib.rs<br/>single file]
    Tmpl -- multiple --> MultiLib[Write lib.rs plus<br/>instructions, state,<br/>constants, error modules]

    SingleLib --> CommonFiles
    MultiLib --> CommonFiles

    CommonFiles[Write program Cargo.toml<br/>and Xargo.toml] --> RootFiles[Write root files:<br/>Anchor.toml, Cargo.toml,<br/>.gitignore, .prettierignore]

    RootFiles --> Lang{Language?}
    Lang -- TypeScript default --> TS[Write package.json,<br/>tsconfig.json,<br/>tests/name.ts,<br/>migrations/deploy.ts]
    Lang -- JavaScript --> JS[Write package.json,<br/>tests/name.js,<br/>migrations/deploy.js]
    Lang -- Rust tests --> RS[Write Rust test<br/>scaffold under<br/>programs/name/tests]

    TS --> Keypair
    JS --> Keypair
    RS --> Keypair

    Keypair[Generate program keypair<br/>target/deploy/name-keypair.json] --> WriteId[Write program ID into<br/>declare_id! and Anchor.toml]

    WriteId --> Install{--no-install<br/>passed?}
    Install -- No --> PM[Run package manager install<br/>yarn by default]
    Install -- Yes --> SkipInstall[Skip install]

    PM --> GitCheck
    SkipInstall --> GitCheck

    GitCheck{--no-git<br/>passed?}
    GitCheck -- No --> GitInit[git init]
    GitCheck -- Yes --> SkipGit[Skip git]

    GitInit --> Done([Print: name initialized])
    SkipGit --> Done
```

---

## 4. Command options

| Flag | Purpose |
|------|---------|
| `<name>` | Project name (also drives crate and program naming) |
| `--javascript` / `-j` | Generate JS tests instead of TypeScript |
| `--no-git` | Skip `git init` |
| `--no-install` | Skip dependency installation |
| `--template <single\|multiple>` | Single-file `lib.rs` or modular layout |
| `--test-template <mocha\|jest\|rust>` | Choose the test framework |
| `--package-manager <npm\|yarn\|pnpm>` | Choose the JS package manager |
| `--force` | Initialize even if a directory exists or the name is unusual |

```bash
# Examples
anchor init vault
anchor init vault --javascript
anchor init vault --template multiple --no-git
anchor init vault --test-template rust --no-install
anchor init vault --package-manager pnpm
```

---

## 5. Generated file structure

### Tree

```text
my_project/
├── .git/                       # (unless --no-git)
├── .gitignore
├── .prettierignore
├── Anchor.toml                 # Anchor workspace config
├── Cargo.toml                  # Rust workspace manifest
├── package.json                # JS deps and scripts
├── tsconfig.json               # (TypeScript only)
├── app/                        # Empty, for your frontend
├── migrations/
│   └── deploy.ts               # Deploy script hook
├── programs/
│   └── my_project/
│       ├── Cargo.toml          # Program crate manifest
│       ├── Xargo.toml          # Legacy build config
│       └── src/
│           └── lib.rs          # Program entrypoint
└── tests/
    └── my_project.ts           # Default integration test
```

### Created after other commands

```text
my_project/
├── node_modules/               # after install
├── target/                     # after anchor build
│   ├── deploy/
│   │   ├── my_project.so            # compiled program
│   │   └── my_project-keypair.json  # program keypair
│   ├── idl/
│   │   └── my_project.json          # generated IDL
│   └── types/
│       └── my_project.ts            # generated TS types
└── .anchor/                    # local test ledger and logs
```

### Structure relationships

```mermaid
flowchart TD
    Root["my_project/"] --> AT["Anchor.toml"]
    Root --> RC["Cargo.toml<br/>workspace"]
    Root --> PJ["package.json"]
    Root --> Progs["programs/"]
    Root --> Tests["tests/"]
    Root --> Mig["migrations/"]
    Root --> App["app/"]

    Progs --> PName["my_project/"]
    PName --> PC["Cargo.toml<br/>crate"]
    PName --> Src["src/lib.rs"]

    RC -. "members = programs/*" .-> Progs
    AT -. "programs.localnet" .-> PName
    AT -. "scripts.test" .-> Tests
    AT -. "hooks deploy" .-> Mig
    PJ -. "dev deps for" .-> Tests
```

---

## 6. File-by-file breakdown

### `Anchor.toml`

Main workspace config read by the Anchor CLI.

```toml
[toolchain]

[features]
resolution = true
skip-lint = false

[programs.localnet]
my_project = "Fg6PaFpoGXkYsidMpWTK6W2BeZ7FEfcYkg476zPFsLnS"

[registry]
url = "https://api.apr.dev"

[provider]
cluster = "localnet"
wallet = "~/.config/solana/id.json"

[scripts]
test = "yarn run ts-mocha -p ./tsconfig.json -t 1000000 tests/**/*.ts"
```

| Section | Role |
|---------|------|
| `[toolchain]` | Pin Anchor and Solana versions (optional) |
| `[features]` | `resolution` enables account resolution; `skip-lint` toggles lints |
| `[programs.<cluster>]` | Maps program name to its on-chain ID, per cluster |
| `[registry]` | Anchor program registry URL |
| `[provider]` | Target cluster and the wallet that pays and signs |
| `[scripts]` | Named scripts; `test` is run by `anchor test` |

### Root `Cargo.toml`

```toml
[workspace]
members = [
    "programs/*"
]
resolver = "2"

[profile.release]
overflow-checks = true
lto = "fat"
codegen-units = 1

[profile.release.build-override]
opt-level = 3
incremental = false
codegen-units = 1
```

Release profile hardening: `overflow-checks = true` makes arithmetic overflow panic instead of wrapping, which is a security default.

### `programs/<name>/Cargo.toml`

```toml
[package]
name = "my_project"
version = "0.1.0"
description = "Created with Anchor"
edition = "2021"

[lib]
crate-type = ["cdylib", "lib"]
name = "my_project"

[features]
default = []
cpi = ["no-entrypoint"]
no-entrypoint = []
no-idl = []
no-log-ix-name = []
idl-build = ["anchor-lang/idl-build"]

[dependencies]
anchor-lang = "0.30.1"
```

| Item | Meaning |
|------|---------|
| `cdylib` | Builds the deployable `.so` BPF/SBF binary |
| `lib` | Lets other crates depend on this program (CPI) |
| `cpi` | Exposes CPI helpers for other programs |
| `no-entrypoint` | Strips the entrypoint when used as a dependency |
| `idl-build` | Enables IDL generation at build time |

### `programs/<name>/src/lib.rs` (single template)

```rust
use anchor_lang::prelude::*;

declare_id!("Fg6PaFpoGXkYsidMpWTK6W2BeZ7FEfcYkg476zPFsLnS");

#[program]
pub mod my_project {
    use super::*;

    pub fn initialize(ctx: Context<Initialize>) -> Result<()> {
        msg!("Greetings from: {:?}", ctx.program_id);
        Ok(())
    }
}

#[derive(Accounts)]
pub struct Initialize {}
```

```mermaid
flowchart LR
    A[declare_id!] --> B[Program ID baked into binary]
    C["#[program] mod"] --> D[Instruction handlers]
    E["#[derive Accounts]"] --> F[Account validation structs]
    D --> G[Context of Accounts type]
    F --> G
```

### `tests/<name>.ts`

```typescript
import * as anchor from "@coral-xyz/anchor";
import { Program } from "@coral-xyz/anchor";
import { MyProject } from "../target/types/my_project";

describe("my_project", () => {
  anchor.setProvider(anchor.AnchorProvider.env());

  const program = anchor.workspace.MyProject as Program<MyProject>;

  it("Is initialized!", async () => {
    const tx = await program.methods.initialize().rpc();
    console.log("Your transaction signature", tx);
  });
});
```

`anchor.workspace.MyProject` is resolved from `Anchor.toml` and the generated IDL.

### `migrations/deploy.ts`

```typescript
const anchor = require("@coral-xyz/anchor");

module.exports = async function (provider) {
  anchor.setProvider(provider);
  // Add your deploy script here.
};
```

Runs after `anchor migrate`. Use it for post-deploy setup such as initializing state accounts.

### `package.json`

```json
{
  "license": "ISC",
  "scripts": {
    "lint:fix": "prettier */*.js \"*/**/*{.js,.ts}\" -w",
    "lint": "prettier */*.js \"*/**/*{.js,.ts}\" --check"
  },
  "dependencies": {
    "@coral-xyz/anchor": "^0.30.1"
  },
  "devDependencies": {
    "chai": "^4.3.4",
    "mocha": "^9.0.3",
    "ts-mocha": "^10.0.0",
    "@types/bn.js": "^5.1.0",
    "@types/chai": "^4.3.0",
    "@types/mocha": "^9.0.0",
    "typescript": "^4.3.5",
    "prettier": "^2.6.2"
  }
}
```

### `.gitignore` (typical)

```text
.anchor
.DS_Store
target
**/*.rs.bk
node_modules
test-ledger
.yarn
```

---

## 7. Program ID lifecycle

```mermaid
flowchart TD
    A[anchor init] --> B[Generate keypair]
    B --> C[target/deploy/name-keypair.json]
    C --> D[Derive public key]
    D --> E[declare_id! in lib.rs]
    D --> F[programs.localnet in Anchor.toml]

    G[anchor keys sync] --> H{IDs match<br/>keypair?}
    H -- No --> I[Rewrite declare_id!<br/>and Anchor.toml]
    H -- Yes --> J[No change]

    K[anchor build] --> L[Compile .so and IDL]
    L --> M[anchor deploy]
    M --> N[Program live at that ID]
```

Notes:

- The keypair lives in `target/`, which is git-ignored. **Back it up** if you plan to deploy to mainnet, because losing it means losing upgrade control tied to that ID.
- `anchor keys list` prints the current program IDs.
- `anchor keys sync` re-syncs `declare_id!` and `Anchor.toml` from the keypair files.

---

## 8. Template variants

### `--template multiple`

```text
programs/my_project/src/
├── lib.rs
├── constants.rs
├── error.rs
├── instructions/
│   ├── mod.rs
│   └── initialize.rs
└── state/
    └── mod.rs
```

```mermaid
flowchart TD
    Lib[lib.rs<br/>declare_id and #program] --> Ins[instructions/mod.rs]
    Lib --> St[state/mod.rs]
    Lib --> Err[error.rs]
    Lib --> Const[constants.rs]
    Ins --> Init[initialize.rs<br/>handler and Accounts]
    Init --> St
    Init --> Err
```

| Template | Best for |
|----------|----------|
| `single` | Learning, quick prototypes |
| `multiple` | Real projects with many instructions and accounts |

### `--test-template`

```mermaid
flowchart LR
    T{--test-template} --> M[mocha<br/>ts-mocha runner<br/>default]
    T --> J[jest]
    T --> R[rust<br/>programs/name/tests<br/>uses solana-program-test<br/>or litesvm]
```

---

## 9. What to run after init

```mermaid
flowchart LR
    A[anchor init] --> B[anchor build]
    B --> C[anchor keys sync]
    C --> D[anchor test]
    D --> E{Deploy?}
    E -- Local --> F[solana-test-validator<br/>then anchor deploy]
    E -- Devnet --> G[anchor deploy<br/>--provider.cluster devnet]
```

```bash
cd my_project

anchor build          # compile program, generate IDL and types
anchor keys list      # check program ID
anchor keys sync      # sync IDs if they mismatch
anchor test           # start local validator, deploy, run tests
```

### Common gotchas

| Problem | Cause | Fix |
|---------|-------|-----|
| `declare_id!` mismatch error | Keypair and source out of sync | `anchor keys sync` |
| Name has hyphens | Crate names use snake_case | Use `my_project`, not `my-project` |
| Version mismatch warnings | CLI vs `anchor-lang` crate versions | Pin via `[toolchain]` in `Anchor.toml` or use `avm use <version>` |
| Tests cannot find the IDL | Program not built yet | Run `anchor build` first |
| Install step slow or failing | Network or package manager issues | Use `--no-install`, then install manually |

---

## Quick reference

```text
anchor init <name>        scaffold a workspace
anchor build              compile and generate IDL
anchor test               local validator and tests
anchor deploy             deploy to configured cluster
anchor keys list|sync     inspect or sync program IDs
anchor migrate            run migrations/deploy script
anchor idl init|upgrade   publish or update the on-chain IDL
```