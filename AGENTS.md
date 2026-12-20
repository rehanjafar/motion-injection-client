# Repository guidance

On macOS run `sh scripts/test-core.sh`. For device builds follow README.md, including the pinned device library. Simulator or core checks do not validate physical phone, VPN or locked-screen behavior. Keep pairing files private and retain inherited attribution.
Define an observable completion criterion before a behavior change. Use a small regression test or a real interaction when it provides meaningful evidence. Report checks actually run and any blockers; do not weaken checks to obtain a pass.

Keep persistent instructions limited to project facts, constraints and commands that are not reliably discoverable. Put enforceable requirements in tests or CI, and read detailed documentation only when relevant.
