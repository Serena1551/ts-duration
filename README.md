# Duration parse/format

Parse '1h30m' style durations to seconds and back — dependency-free.

TypeScript Duration uses only the typescript standard library; there is no service or dependency to install.

```
duration.ts
```
Run the TypeScript Duration test next to the implementation for concrete examples.

## Questions people ask

**Is there an SDK I should install first?**  
No. `duration.test.ts` reaches the call over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a duration example that is the entire dependency story.
