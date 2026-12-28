# Defensive control assessment

For each completed lab, describe the failed security property and select a control at the component that owns the decision. Consider independent authorization and least privilege, tenant and data isolation, trusted context separation, input validation and safe output handling, tool governance and human approval, audit logging, and fail-safe behavior.

Use the [mitigation register](mitigation-register.csv) for proposed controls and the [verification template](../templates/defensive-verification.md) for executed checks. Use synthetic data and report both permitted and denied behavior when the fixture supports it. Mark a control as proposed until there is implementation evidence and as unverified until a check supports the stated result.

Model output can inform a decision. The application remains responsible for access to data, tool execution, and effects on external systems.
