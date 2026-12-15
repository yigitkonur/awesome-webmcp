# API Quick Reference

> **Current state (Dec 2026):** Chrome's origin trial (149+) exposes `document.modelContext`, and the example below matches it. `navigator.modelContext`, `provideContext()`, `unregisterTool()` and `clearContext()` come from earlier drafts and are not in Chrome. The spec has since moved tool *registration* to `window.toolManager.registerTool()` ([#416](https://github.com/webmachinelearning/webmcp/pull/416)), with `document.modelContext` keeping `getTools()` / `executeTool()`; this is behind the `WebMCPv2` flag in Canary.

### [Imperative API](https://webmachinelearning.github.io/webmcp)

```javascript
// Register a tool (#15)
const controller = new AbortController();
await document.modelContext.registerTool({
  name: "searchFlights",
  description: "Search for available flights between two airports",
  inputSchema: {
    type: "object",
    properties: {
      origin:      { type: "string", description: "IATA code (e.g. LHR)" },
      destination: { type: "string", description: "IATA code (e.g. JFK)" },
      date:        { type: "string", format: "date" }
    },
    required: ["origin", "destination", "date"]
  },
  annotations: { readOnlyHint: true },  // #53
  execute: async ({ origin, destination, date }) => {
    const results = await searchFlightsAPI(origin, destination, date);
    return { content: [{ type: "text", text: JSON.stringify(results) }] };
  }
}, { signal: controller.signal });

// Remove the tool
controller.abort();

// List and call tools (what an agent does)
const [tool] = await document.modelContext.getTools();
const result = await document.modelContext.executeTool(tool, { origin: "LHR", destination: "JFK", date: "2027-01-10" });
```

### [Declarative API](https://github.com/webmachinelearning/webmcp/pull/76)

```html
<form toolname="book_table"
      tooldescription="Reserve a table at this restaurant"
      toolautosubmit action="/api/reserve">
  <input type="date" name="date" required toolparamdescription="Reservation date">
  <input type="time" name="time" required toolparamdescription="Reservation time">
  <input type="number" name="guests" min="1" max="20" required>
  <button type="submit">Reserve</button>
</form>
```

### [Events & CSS](https://webmachinelearning.github.io/webmcp)

```javascript
form.addEventListener("submit", (e) => {
  if (e.agentInvoked) {
    e.preventDefault();
    e.respondWith(handleAgentSubmission(e));
  }
});

window.addEventListener('toolactivated', ({ toolName }) => { /* ... */ });
window.addEventListener('toolcancel', ({ toolName }) => { /* ... */ });
```

```css
form:tool-form-active { outline: 2px solid #4CAF50; }
button:tool-submit-active { background: #FFD700; }
```

### [User Interaction](https://github.com/webmachinelearning/webmcp/issues/21)

```javascript
execute: async ({ productId }, agent) => {
  const ok = await agent.requestUserInteraction(async () => {
    return confirm(`Purchase ${productId}?`);
  });
  if (!ok) throw new Error("Canceled");
  return { content: [{ type: "text", text: "Purchased" }] };
}
```
