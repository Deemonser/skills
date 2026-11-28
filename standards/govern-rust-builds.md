# Govern Rust Builds（Rust 构建管理）

## 核心流程

1. **Establish the build contract**: Read `Cargo.toml`, `rust-toolchain*`, `.cargo/config*`
2. **Run preflight check**: Use `cargo metadata` to understand build scope
3. **Select narrowest command**: Use `cargo check`, `cargo test`, `cargo clippy` in order
4. **Keep dev loop fast**: Preserve cache and profile stability
5. **Diagnose issues**: Compare preflight with command history
6. **Clean safely**: Use `--dry-run` before actual cleanup

## 关键原则

- Do not weaken correctness checks for speed
- Preserve repository-required gates
- Do not change build config as incidental optimization
- Never use `--workspace` as substitute for impact analysis
- Keep incremental compilation when disk budget allows

## 应用场景

用于 Rust 项目的构建时间管理和缓存管理。
