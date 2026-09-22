# OpenHuman — Setup Notes

## What It Is
Personal AI superintelligence — desktop app (React + Tauri v2) with Rust core.
- JSON-RPC / CLI interface
- Sandboxed QuickJS skills
- Community-oriented AI assistant

## Stack
- Frontend: React
- Desktop: Tauri v2 (Rust)
- Skills: QuickJS (sandboxed)
- Core: Rust (JSON-RPC / CLI)

## CEO Assignment
Nathan — personal AI desktop infrastructure

## Status
Intake — early beta; cloned and ready for exploration

## Setup
```bash
cd ~/.openclaw/repos/openhuman
# Requires Rust + Node.js
npm install   # frontend deps
cargo build   # Rust core
```

## Key Docs
- Architecture: gitbooks/developing/architecture.md
- Frontend: gitbooks/developing/frontend.md
- Tauri shell: gitbooks/developing/tauri-shell.md

## Notes (2026-05-12)
- tinyhumans.ai project
- Rust Cargo.lock present — Rust toolchain required
- Early beta status per README
- Good alternative to Hermes Agent for desktop-first workflow
