# ADR-001: Hardware Selection

## Status

Accepted

## Context

Need to build a homelab for learning cloud/AI/infrastructure skills.

## Decision

- **Primary compute:** 2x Dell Optiplex (i5-10500T, 32GB RAM)
  - Quiet, low power, affordable used market
  - Sufficient for Docker containers and light AI inference
- **Always-on services:** ZimaBoard (Celeron N5105, 8GB RAM)
  - Extremely low power (~6W)
  - Built-in GPIO for future projects
- **AI inference:** Jetson Orin Nano
  - CUDA support for GPU-accelerated inference
  - Low power compared to desktop GPU

## Alternatives Considered

- Raspberry Pi 5: Not enough RAM for LLMs
- Intel NUC: More expensive than used Optiplex
- Desktop with GPU: Too loud and power-hungry for 24/7

## Consequences

- Positive: Low power bill, quiet operation, scalable
- Negative: Limited GPU compute for training (Jetson is inference-focused)
