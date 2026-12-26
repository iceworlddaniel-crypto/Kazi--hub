# Security Review

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | `kazi_hub_improved.html` | 71, 92 | Unsafe inline JavaScript handlers with localStorage IDs allow stored DOM/script injection | 8/10 |
| 2 | 🟡 MEDIUM | `kazi_hub_orders.html` | 39 | Mutable Supabase CDN dependency without Subresource Integrity | 8/10 |
