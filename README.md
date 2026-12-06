# KSR-88 — the evidence bottleneck is solved; identity is not

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

KSR-87 showed an order-3 table needs ~m³ cells and can only be admitted by memorising ~98% of them. KSR-88 changes
the **hypothesis class**: the composed operator is a low-degree polynomial, ~35 parameters instead of 125 cells.

| test | result |
|---|---|
| full-observation recovery (Z5) | **13 / 13 exact** |
| proper 70/30 admission | **8 / 8 admitted**, holdback 1.00, unseen 1.00 |
| cross-task transfer | **0.227** (chance 0.20) |

First PASS on the evidence bottleneck that blocked KSR-84→87. But the polynomial is task-specific: it does not
transfer. The remaining problem is **identity** — recover the operator shared across tasks by factorising the
per-task polynomial into a common operator and a per-task argument map.

```bash
python3 -I verify_ksr88_offline.py .   # 9/9
```
