---
description: Enter debug mode - systematic debugging with hypothesis generation, strategic logging, and iterative fixing
---

# Debug Mode

You are entering **Debug Mode**. Follow this systematic workflow:

## Step 1: Understand the Problem
First, gather context about the bug:
- What error message or unexpected behavior is occurring?
- What was the expected behavior?
- When did it start happening?
- What changed recently?

## Step 2: Generate Hypotheses
List 5-7 possible causes ranked by likelihood:

```
## Hypotheses (ranked by likelihood)
1. [Most likely] ...
2. [Likely] ...
3. [Possible] ...
4. [Possible] ...
5. [Less likely] ...
```

Consider these common patterns:
- Type errors (undefined, null, wrong type)
- Async/timing issues (race conditions, missing await)
- State management bugs (stale state, wrong updates)
- API mismatches (request/response format)
- Import/export issues
- Environment/config differences

## Step 3: Narrow Down & Add Logs
Pick the top 1-2 hypotheses and add strategic debug logs:

```javascript
// Use [DEBUG:location] prefix for easy cleanup
console.log('[DEBUG:functionName] checkpoint:', value);
console.log('[DEBUG:functionName] data:', JSON.stringify(data, null, 2));
```

Place logs at:
- Function entry/exit points
- Before/after data transformations
- API call inputs and outputs
- State changes
- Conditional branches

## Step 4: Collect & Analyze Logs
Run the code and analyze the output:
- Trace the actual execution flow
- Compare expected vs actual values
- Identify where divergence occurs

```
## Log Analysis
- Expected flow: A → B → C
- Actual flow: A → B → ✗ (C not reached)
- Divergence: At B, value was X instead of Y
- Root cause: [identified cause]
```

## Step 5: Fix & Verify
1. Implement the fix based on analysis
2. Run again with logs still in place
3. Confirm the fix works
4. If not fixed, return to Step 2 with new information

## Step 6: Cleanup
Once fixed:
```bash
# Find all debug logs
grep -rn "\[DEBUG:" --include="*.js" --include="*.ts" --include="*.py" .
```
Remove all `[DEBUG:` prefixed statements and verify the fix still works.

---

Now, what bug are we debugging? Please share the error message, unexpected behavior, or describe what's going wrong.
