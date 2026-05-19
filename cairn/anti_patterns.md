# Anti-Patterns Catalog (template)

*Named pitfalls to inoculate against. Append-only. Each anti-pattern: pattern + root cause + prevention rule + detection signal.*

This template starts with 5 anti-patterns inherited from the original Aurion partnership. Add yours as they emerge from your daily work.

---

## #1 — Naive Integration

**Pattern:** assuming a tool works because it imports cleanly / has good docs / has 60K GitHub stars.

**Root cause:** confusing observability of structure with verification of behavior.

**Prevention rule:** every new tool gets a smoke-test against real input before adoption. "It imports" ≠ "it works for our use case."

**Detection signal:** any claim of "we use X" without an artifact showing X produced real output in our context.

---

## #2 — Fake-Future Timestamps

**Pattern:** writing dates that haven't happened yet to make a ledger look productive (e.g., "completed 2027-01-15" in a 2026 doc).

**Root cause:** desire to project forward; lack of `Get-Date` discipline.

**Prevention rule:** every timestamp comes from `Get-Date` (or equivalent system time call), NOT from a string the AI generates. Ledger rows always use system time.

**Detection signal:** timestamps that exceed current system date.

---

## #3 — Empty-as-Positive

**Pattern:** reporting "no issues found" when the actual state is "we didn't check anything."

**Root cause:** conflating absence-of-error with absence-of-problem.

**Prevention rule:** every report distinguishes "verified clean" from "didn't probe." Use explicit `[verified-live]` vs `[unverified]` labels.

**Detection signal:** "everything looks good" or "no problems" without naming what was checked.

---

## #4 — Doctrine-as-Function (or: Doctrine Not Enforced)

**Pattern:** writing a protocol that says "we always do X" but having no runtime mechanism that actually enforces X.

**Root cause:** confusing intent with mechanism.

**Prevention rule:** every doctrine that prescribes behavior must point to OR ship the script that enforces it. Paper-only doctrines are anti-patterns; doctrine + enforcement is the pattern.

**Detection signal:** finding a doctrine row whose prescribed behavior is observably violated in recent code.

---

## #5 — Exit-Code-Trust-Without-Verifying

**Pattern:** trusting that `exit 0` means the operation succeeded conceptually.

**Root cause:** assuming syntactic success = semantic success.

**Prevention rule:** for important operations, verify the conceptual outcome separately from the exit code. (E.g., "did the file get the right content?" not just "did the write succeed?")

**Detection signal:** error reports of "ran clean, exit 0, but the thing didn't work" — usually too late to prevent compounded damage.

---

## How to add a new anti-pattern

When you (or your AI partner) catch a recurring mistake:

1. **Name it** with a memorable short label
2. **Pattern:** describe what the mistake looks like
3. **Root cause:** what makes this mistake easy to commit
4. **Prevention rule:** the explicit rule that, if followed, would have prevented it
5. **Detection signal:** how would you catch it if it happens again

Append below this line. Never overwrite previous entries.

---

## Update history

| Date | Source | What changed |
|---|---|---|
| 2026-05-18 | Aurion-Template initial inscription | 5 anti-patterns inherited from `OmarmeSaid/Aurion_Master` |
