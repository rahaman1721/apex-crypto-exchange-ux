# Accessibility & Web3 Signing Safety Audit — Apex Crypto UX

- **Non-Color Trade Signals:** Bid/Ask order book rows and PnL changes pair green/red colors with `+`/`-` signs and directional arrows for color-vision deficiency safety.
- **Tabular Numerals:** Price ticks and wallet balances enforce monospace `tabular-nums` alignment so fast `wss://` order updates do not cause layout jitter.
- **Clear Signing Confirmation:** EIP-4361 / EIP-1559 signing modals display explicit slippage caps, gas estimates, and destination contract previews before confirmation.
