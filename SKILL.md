---
name: codex-quota
description: Check the signed-in Codex account's remaining quota, usage percentages, local reset times or a requested quota checkpoint during work. Separate from context length and API billing.
---

Use the read-only Codex app tool get_usage_limits. Inspect rateLimitsByLimitId.codex first, falling back to rateLimits. Report other requested buckets separately. For primary and secondary use windowDurationMins as the actual interval. Remaining is clamp(100 - usedPercent, 0, 100). Missing values are unknown. Convert resetsAt (epoch seconds) to the user's time zone from codex_apps_client_time_context. Use the current UTC clock for a countdown rounded up to minutes. Refresh once if a reset appears past due.

Give a short answer in the user's language with the check time, percent remaining and local reset date/time. These are account-wide snapshots. Never expose IDs, raw account responses or credentials. If unavailable say which data is missing. Do not infer usage from token counts, read session logs, spend credits or trigger a reset.

For a requested work budget, check before starting, after each tested stage and during long stages near the threshold. Compare the lowest known applicable remaining percentage to the user's threshold (inclusive). If reached, stop taking on new tasks, preserve the last working state, document tests, remaining work and next steps in the requested handoff files. If monitoring becomes unavailable, flag the gap before planning more work. No background monitoring is implied.

In functions.exec the following optional helper returns a redacted snapshot for the standard bucket.

```js
const quota = async () => {
  const read = response => response.structuredContent ?? JSON.parse(response.content.find(c => c.type === "text").text)
  const data = read(await tools.mcp__codex_app__get_usage_limits({}))
  const zone = read(await tools.mcp__codex_app__codex_apps_client_time_context({})).timeZone
  const now = Date.parse((await tools.clock__curr_time({})).current_time.replace(" UTC","Z").replace(" ","T"))
  const local = new Intl.DateTimeFormat("en-GB", {timeZone:zone, dateStyle:"medium", timeStyle:"medium"})
  const bucket = data.rateLimitsByLimitId?.codex ?? data.rateLimits
  if (!bucket) throw new Error("Codex limits unavailable")
  const windows = [bucket.primary,bucket.secondary].filter(Boolean).map(w => {
    const reset = Number.isFinite(w.resetsAt) ? w.resetsAt * 1000 : null
    const mins = reset === null ? null : Math.ceil((reset - now)/60000)
    return {windowMinutes:w.windowDurationMins, used:w.usedPercent ?? null,
      remaining:Number.isFinite(w.usedPercent) ? Math.min(100,Math.max(0,100-w.usedPercent)) : null,
      resetLocal:reset === null ? null : local.format(reset),
      timeLeft:mins === null ? null : mins <= 0 ? "refresh required" : Math.floor(mins/1440)+"d "+Math.floor(mins%1440/60)+"h "+mins%60+"m"}
  })
  return {zone, checked:local.format(now), windows}
}
text(await quota())
```
