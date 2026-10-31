# Duration parse/format

Parsing human-readable time strings like '1h30m' into integer seconds seems trivial until you encounter edge cases like negative durations, integer overflow on massive inputs, or ambiguous unit overlaps. I typically prefer Python's standard library for this kind of backend text parsing, but this specific TypeScript implementation restricts itself to built-in modules to avoid pulling in unvetted external dependencies. You must weigh the operational convenience of a zero-dependency parser against the risk of unhandled format exceptions when a client inevitably submits malformed strings. Consider the following trade-offs before integrating this into your data layer.

| Strategy | Dependency Footprint | Failure Mode Risk |
|---|---|---|
| Stdlib Regex | Zero | High (manual validation required) |
| External Package | High | Low (adds supply chain risk) |

```
duration.ts
```

Executing the TypeScript test suite adjacent to the core implementation provides the most reliable verification of these boundary conditions. This ensures you understand exactly where the parser throws an exception rather than relying on optimistic assumptions about client input validity.