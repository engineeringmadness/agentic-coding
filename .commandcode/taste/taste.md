# Taste

## Environment & Tooling

- Wants install paths kept cross-platform: when adding a new tool/step, mirror it across every platform route (Windows PowerShell `setup-windows.ps1`, Linux/macOS bash `setup-linux.sh`, README) instead of dropping or consolidating one route. Confidence: 0.7
- Wants the Herdr Command Code mod to be a mandatory, non-optional step in the setup flows. Confidence: 0.85

## Workflow

- Wants changes shipped end-to-end: after implementing, commit on a feature branch, push, and open a PR against the default branch rather than leaving edits local. Confidence: 0.55

## Git & Attribution

- Wants commits credited only to them (Karan Gupta) or CommandCodeBot — no `cursoragent`/`claude` authors or co-author trailers ending up in the GitHub contributor graph. Confidence: 0.6
