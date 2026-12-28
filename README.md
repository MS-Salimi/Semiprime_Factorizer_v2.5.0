# Semiprime_Factorizer v2.5.0
<p align="center">
  <a href="https://github.com/MS-Salimi/Semiprime_Factorizer_v2.5.0/releases/latest">
    <img src="https://img.shields.io/github/v/release/MS-Salimi/Semiprime_Factorizer_v2.5.0?style=flat-square&color=2563eb&label=Latest%20Release" alt="Latest Release">
  </a>
  <a href="https://github.com/MS-Salimi/Semiprime_Factorizer_v2.5.0/releases">
    <img src="https://img.shields.io/github/downloads/MS-Salimi/Semiprime_Factorizer_v2.5.0/total?style=flat-square&color=16a34a&label=Downloads" alt="Total Downloads">
  </a>
  <a href="https://github.com/MS-Salimi/Semiprime_Factorizer_v2.5.0/actions/workflows/build-windows-exe.yml">
    <img src="https://github.com/MS-Salimi/Semiprime_Factorizer_v2.5.0/actions/workflows/build-windows-exe.yml/badge.svg" alt="Build Semiprime_Factorizer EXE">
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square" alt="Windows x64">
  <img src="https://img.shields.io/badge/Built%20with-Rust%20%2B%20egui-dea584?style=flat-square&logo=rust&logoColor=white" alt="Rust + egui">
</p>

<p align="center">
  <a href="https://github.com/MS-Salimi/Semiprime_Factorizer_v2.5.0/releases/latest/download/Semiprime_Factorizer.exe">
    <img src="https://img.shields.io/badge/Download_Latest-Semiprime__Factorizer.exe-16a34a?style=for-the-badge&logo=github&logoColor=white" alt="Download Semiprime_Factorizer.exe">
  </a>
</p>

**Developer:** `MS_Salimi`  
**Version:** `2.5.0`  
**Build Date:** `2026-12-28`  
**Target Artifact:** `Semiprime_Factorizer.exe` (Standalone Windows x64, 100% Pure Rust)

`Semiprime_Factorizer` is a dual-layer, multi-threaded Windows desktop and CLI application written in pure Rust (`eframe` / `egui`). Given any $k$-digit semiprime $x = m \times n$ ($m \le n$), it systematically narrows the permissible digit lengths $(d_m, d_n)$ and per-place decimal digit sets of both factors before resolving $m$ and $n$ through a tiered native 128-bit Montgomery and arbitrary-precision (`BigUint`) factorization engine.

---

## Architectural Highlights (v2.5.0 Dual-Layer Engine)

1. **Zero-BigInt Fast Path (`1` to `38` Digits — `src/montgomery.rs`)**
   - Uses exact 128×128 → 256-bit widening multiplication and **128-bit Montgomery Reduction (REDC)** with Newton-Raphson modular inverses to eliminate slow binary shift-add loops, achieving a **10×–20× speedup** on 20- to 38-digit moduli.
   - Combines Montgomery-accelerated Miller-Rabin primality testing, parallel Base-10 Hensel lifting with 10-bit `u16` digit bitmasks, native Fermat probing, and multi-threaded Montgomery-domain Brent Pollard-Rho.
   - Automatically escalates hard 27- to 38-digit balanced inputs to the parallel quadratic sieve.

2. **Arbitrary-Precision Pure-Rust Engine (`39` to `95+` Digits — `src/bigint_factor.rs`)**
   - Built strictly on pure-Rust crates (`num-bigint`, `num-traits`, `num-integer`)—requiring zero C toolchains, zero GMP libraries, and zero MinGW/MSYS2 setup on GitHub Actions.
   - Executes a four-tier parallel solver:
     - **BigUint Fermat Probe:** Resolves prime squares and close factors near $\sqrt{x}$ even at 95+ digits in milliseconds.
     - **Parallel BigUint Pollard-Rho:** Quickly extracts small-to-medium factors across CPU cores.
     - **Parallel Lenstra ECM (Suyama Montgomery Projective XZ Ladder):** Performs inversion-free Stage 1 + sequential differential-addition Stage 2 across progressive bounds to extract 10- to 22-digit factors from 95-digit unbalanced semiprimes.
     - **Parallel Multi-Polynomial Quadratic Sieve (SIQS/MPQS):** Uses $A = q^2$ polynomials, Tonelli-Shanks roots, single large-prime relation combining, and packed-`u64` $\mathrm{GF}(2)$ Gaussian elimination to factor balanced multi-digit semiprimes up to ~55–60 digits in pure Rust.

3. **Asynchronous Background Execution & Cooperative Cancellation**
   - All computations run inside a dedicated background `std::thread`, streaming live phase progress and elapsed time over an `mpsc` channel to the `egui` interface.
   - The UI remains 100% responsive at 60 FPS during heavy factorizations and provides an active **Cancel / Stop** button backed by `Arc<AtomicBool>` to halt all worker threads cleanly.

4. **Multi-Core Parallelism (`std::thread`)**
   - Automatically detects host CPU cores via `std::thread::available_parallelism()` and distributes Hensel unit-pair branches, Pollard-Rho walks, ECM curves, and SIQS polynomial sieving across concurrent workers.

5. **Self-Contained Windows Executable & Custom Metadata**
   - Links the Microsoft C Runtime statically (`+crt-static`) so `Semiprime_Factorizer.exe` runs directly on Windows 10/11 (64-bit) with no external DLLs.
   - Embeds `assets/Prism_2rays.ico` and full Windows File Properties (`CompanyName = MS_Salimi`, `BuildDate = 2026-12-28`, `ProductVersion = 2.5.0`, `FileVersion = 2.5.0.0`).

---

## Project Layout and Script Documentation

Each source, build, and workflow file begins with a formal English header specifying its purpose, internal structure, required inputs, and final output.

| Path | Role & Structure | Inputs | Output |
| :--- | :--- | :--- | :--- |
| `Cargo.toml` | Package manifest (`Semiprime_Factorizer` v2.5.0, author `MS_Salimi`), pure-Rust dependencies, and release LTO profile. | Rust toolchain, `src/`, `assets/`, `build.rs`. | Compiles `Semiprime_Factorizer.exe`. |
| `.cargo/config.toml` | Enables `+crt-static` on `x86_64-pc-windows-msvc`. | Windows MSVC Cargo build. | Eliminates VC++ Redistributable DLL dependency. |
| `build.rs` | Zero-dependency build script discovering Windows SDK `rc.exe` (or `windres`) and compiling `assets/app.rc`. | `assets/app.rc`, `assets/Prism_2rays.ico`. | Links compiled icon and `VERSIONINFO` into `.exe`. |
| `assets/app.rc` | Windows Resource Script binding `Prism_2rays.ico` and Properties metadata (`MS_Salimi`, `2026-12-28`, `2.5.0`). | `assets/Prism_2rays.ico`. | Embedded PE icon and Properties metadata. |
| `assets/Prism_2rays.ico` | Multi-resolution Windows icon (`16×16` to `256×256`). | Linked via `assets/app.rc`. | Explorer, Desktop, and Taskbar icon. |
| `assets/window_icon_64x64.rgba` | Raw `64×64` RGBA window icon buffer. | Embedded via `include_bytes!` in `src/main.rs`. | Desktop title-bar icon in `eframe`. |
| `src/montgomery.rs` | 128-bit widening multiplication, `Montgomery128` REDC engine, fast Miller-Rabin, and parallel Montgomery Brent Pollard-Rho. | Odd `u128` moduli, thread count, cancel flag. | High-speed 1–38 digit primality and factoring. |
| `src/bigint_factor.rs` | Arbitrary-precision Miller-Rabin, Fermat, parallel Pollard-Rho, parallel Suyama ECM (Stage 1 + Stage 2), and parallel MPQS/SIQS + $\mathrm{GF}(2)$ solver. | `BigUint` composite $x$, threads, cancel flag, progress callback. | Non-trivial factor `Option<BigUint>` and live telemetry. |
| `src/engine.rs` | Dual-layer 7-stage digit-constraint pipeline (digit rules, perfect squares, interval tightening, unit lock, tens parity, $W_{30}$ filter, parallel Hensel lifting, and Layer 1/Layer 2 dispatch). | `BigUint` $x \ge 4$, threads, cancel flag, callback. | `FactorizationReport` (factors, stage tables, Hensel trace). |
| `src/ui.rs` | Non-blocking `eframe`/`egui` desktop interface with background thread manager, live progress spinner, Cancel button, KPI cards, 3 interactive tables, and CSV export. | User input $x$ and `WorkerEvent` stream. | Interactive GUI window and optional UTF-8 CSV file. |
| `src/main.rs` | Binary entry point initializing `eframe` with embedded icon and providing an optional `--cli` terminal mode. | Runtime GUI input or `--cli` flag. | Desktop GUI or formatted CLI session. |
| `.github/workflows/build-windows-exe.yml` | GitHub Actions pipeline executing `cargo test --release`, compiling `Semiprime_Factorizer.exe`, verifying PE metadata, and publishing artifacts/releases. | GitHub push, `v*` tag, or manual dispatch. | Downloadable `Semiprime_Factorizer.exe`. |

---

## Building `Semiprime_Factorizer.exe` via GitHub Actions

No local Rust compiler or Visual Studio installation is required to produce the Windows executable:

1. **Create a new empty GitHub Repository** (for example, `Semiprime_Factorizer`). Do not initialize it with a default README or `.gitignore`.
2. **Upload the extracted project root** so that `Cargo.toml`, `build.rs`, `src/`, `assets/`, `.cargo/config.toml`, and `.github/workflows/build-windows-exe.yml` sit directly at the top level of the repository.
   - Using Git from the extracted folder ensures hidden directories (`.cargo/` and `.github/`) are included:
     ```bash
     git init
     git add .
     git commit -m "Release v2.5.0: Semiprime_Factorizer dual-layer Rust engine"
     git branch -M main
     git remote add origin https://github.com/<USERNAME>/<REPOSITORY>.git
     git push -u origin main
     ```
3. **Monitor the automated build:** Open the **Actions** tab on GitHub. The workflow **`Build Semiprime_Factorizer EXE`** starts automatically (or can be triggered manually via **Run workflow**). It runs the full release unit test suite (including 24-digit Montgomery Rho, 24-digit SIQS, and 95-digit ECM/Fermat tests) and compiles `Semiprime_Factorizer.exe`.
4. **Download the binary:**
   - **Temporary download (90 days):** Open the completed green workflow run and download **`Semiprime_Factorizer-windows-x64`** from the **Artifacts** section.
   - **Permanent download link:** Publish a GitHub Release tagged **`v2.5.0`**; the workflow automatically attaches **`Semiprime_Factorizer.exe`** to the Release **Assets** list.

---

## Operating `Semiprime_Factorizer.exe`

Launch the application by double-clicking **`Semiprime_Factorizer.exe`** on Windows 10 or Windows 11 (64-bit). To inspect the embedded build metadata, right-click the executable and open **Properties → Details** (`Product version: 2.5.0`, `Company / Author: MS_Salimi`, `BuildDate: 2026-12-28`).

### Interactive Controls
- **Semiprime `x` Field:** Accepts any positive decimal integer (commas, spaces, and underscores are ignored). Supports 1 to 95+ digits.
- **Factorize (Full):** Runs all 7 stages asynchronously in a background thread and displays the complete stage table and exact factors.
- **Start Step-by-Step / `< Prev Step` / `Next Step >`:** Steps incrementally from Stage 0 (unconstrained search space) through Stage 6 (final digit lock) so you can inspect how digit lengths and permissible digit sets shrink at every rule.
- **Cancel / Stop:** Appears automatically during long computations and terminates all parallel worker threads cleanly without closing the window.
- **Presets Bar:** One-click benchmarks covering 5-digit `(2×4)` and `(3×3)`, 12-digit Hensel, 24-digit Montgomery Rho, 32-digit SIQS, 42-digit BigUint SIQS, 95-digit Unbalanced (ECM), and 95-digit Close-Factor (Fermat) semiprimes.
- **Export CSV & Theme Toggle:** Export the stage table to `Semiprime_Factorizer_<x>_stages.csv` (Excel-compatible UTF-8 BOM) or switch between Light Mode and Dark Mode.

### Interactive Workspace Tabs
1. **Stage-by-Stage Digit Reduction:** Shows each mathematical rule, surviving $(d_m, d_n)$ length pairs, allowed digit sets for $m$ and $n$, remaining search space, visual reduction progress bar, and deduction notes. Clicking any row displays its full details and exact unabbreviated factors in the bottom inspector panel.
2. **Digit-Length Cases $(d_m, d_n)$ & Bounds:** Breaks down every allowed and eliminated digit-length combination with numeric intervals $[m_{\min}, m_{\max}]$, $[n_{\min}, n_{\max}]$, per-place digit masks, and branch counts.
3. **Base-10 Hensel Lifting Trace:** Presents the column-by-column decimal multiplication proof from units ($10^0$) to the most significant digit, displaying $x_j, m_j, n_j$, outgoing carry, partial factors, and modular verification (`OK (mod 10^(j+1))`).

### Command-Line Mode (`--cli`)

For headless or terminal workflows in PowerShell / Command Prompt:

```powershell
.\Semiprime_Factorizer.exe --cli
```
