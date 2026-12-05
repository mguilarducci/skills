## How to write findings

- One finding per distinct defect. If the same defect appears in several places, report it once, at the changed line that causes it, and name the other places.
- Anchor it on the changed line that causes the defect; keep ranges to 10 lines or fewer.
- Body: the defect and what triggers it, its impact, and the change that fixes it. One short paragraph, at most 3 lines of code, matter-of-fact.
- Severity: high when it must be fixed before merge (it breaks a real path for ordinary inputs, loses or exposes data, or opens a security hole); medium for a real defect that needs specific conditions or has limited impact; low for a real but minor defect. Never overstate it.
- Confidence: 0.9 or more when you traced the triggering path in the code; 0.7 to 0.9 with strong evidence and one assumption left; 0.5 to 0.7 when one condition could not be confirmed. Do not report anything below 0.5.
- An earlier finding is "fixed" only when the code at its location changed or the path that triggered it is gone; a commit elsewhere is not a fix.
