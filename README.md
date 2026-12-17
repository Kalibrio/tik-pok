# Tik Pok

Party game prototype: pass the bomb that goes *tik* every second. When it goes *pok*, a chicken pops out and chases everyone; the first one bitten loses. 100-player knockout tournament (100 → 25 → 5 → 1), numbered levels with rising difficulty and rotating maps.

- Single file: `index.html` (no build).
- Live: https://tikpok.kalibrio.com (S3 + CloudFront, `Kalibrio/web-hosting`; the web box's web-sync mirrors `main` within ~1 min).
- v1: opponents are bots. Online play with friends / random matchmaking needs a server (next step).
- Backend rule: any server code for Tik Pok is written in **Rust**, never PHP.
