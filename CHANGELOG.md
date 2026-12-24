# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1]

### Changed
- The package installs as `si_exocortex`. 0.1.0 installed a top-level package called `src`,
  so code written as `from src...` against 0.1.0 has to change.

### Fixed
- The README example imported a class that does not exist.

## [0.1.0] - 2025-01-01

### Added
- Core exocortex: CorticalBus, ComputeEngine, MemoryLayer
- Three-tier memory: Hot (LRU) → Warm (active) → Cold (archive)
- FastAPI server with REST + TAP protocol endpoints
- Shadow rendering pipeline (Plato's Cave TUI)
- K-means dream cycle for memory consolidation
- Resonance engine for cross-agent knowledge detection
- ESP32 TAP protocol support
- SurrealDB backend (with in-memory fallback)
- Cognitive reflex arc for anomaly detection
