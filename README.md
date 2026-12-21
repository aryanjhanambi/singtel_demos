# Singtel AI Pass Web Demos

**Static prototypes of a voucher form and an AI-tool entitlement page.**

This repository presents a two-page browser flow. The voucher form accepts a nonempty input and simulates success; the entitlement page displays tool cards and configured partner links. There is no redemption backend in this checkout.

## Preview locally

From the repository root, with Python 3 installed:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

- [Voucher form](http://127.0.0.1:8000/index.html)
- [Tool entitlement page](http://127.0.0.1:8000/ai-pass.html)

The form's **Continue** button currently opens the hosted entitlement page. Use the second local link above to inspect the local version directly.

## Files

| Path | Purpose |
| --- | --- |
| [`index.html`](index.html) | Voucher-entry and simulated confirmation states |
| [`ai-pass.html`](ai-pass.html) | Tool cards, displayed codes, and partner links |
| [`assets/`](assets/) | Logos and tool icons |

Both pages include their own styles and scripts. No dependencies or build step are required. Partner destinations are configured in `partnerLinks` in `ai-pass.html`; placeholder destinations remain disabled.

This is a UI demonstration. A successful screen state is simulated and does not establish that a real entitlement was activated.
