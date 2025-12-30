## MCP RULES – Playwright Automation

This document defines **mandatory rules** for the Playwright MCP used in this automation project.
Every new test **must comply** with all rules below to ensure maintainability, stability, scalability, and consistency.

---

## General Rules

- ❌ DO NOT use `page.click()`, `page.fill()`, `page.type()` directly inside test files.
- ❌ DO NOT use `waitForTimeout` or any hard-coded waits.
- ✅ ALL interactions must be performed via **Page Objects** or **Components** only.
- ✅ ALL selectors must be defined **once** inside a Page or Component.
- ✅ ALWAYS prefer `data-testid` selectors when available.
- ✅ Tests must represent **business workflows**, not technical UI steps.
- ✅ Each test must be **independent** and must not rely on the state of other tests.
- ❌ DO NOT place complex logic, branching, or loops inside tests – move them to helper methods or components.

### Test Scope & Duplication Rules (CRITICAL)

- ❌ DO NOT generate multiple tests for the same business flow.
- ❌ DO NOT split a single business scenario into multiple similar tests without strong justification.
- ✅ ONE test = ONE meaningful business scenario.
- ✅ Small technical variations (different buttons, UI paths) **do NOT justify additional tests**.
- ✅ If variations are required, use:
  - Data-driven tests
  - Helper methods
  - Parameters
- ❌ MCP must NOT create tests that are technically different but represent the same business outcome.

---

## Page Objects & Components

- Define reusable elements as **private members** inside Pages or Components.
- Define reusable actions as **methods** inside Pages or Components.
- ❌ DO NOT place assertions inside Pages or Components unless they represent a meaningful state (e.g. `isVisible()`).
- Organize Page Objects by **screens, modules, or business domains**.

### Correct Examples
```ts
await loginPage.login(user, password);
await contractPage.approveContract();
await contractsTable.openRowByName('Contract 123');
```

### Incorrect Examples
```ts
await page.click('#submit-btn');
await page.fill('#username', 'user1');
```

---

## Selectors & Elements

Selector priority order:
1. `getByTestId`
2. `getByRole`
3. `getByLabel`
4. `getByText`

Rules:
- ❌ Avoid XPath unless absolutely necessary.
- ✅ Define selectors once and reuse them.
- ✅ Selector names must be **descriptive and business-oriented**.

---

## Waiting & Stability

- ✅ Use Playwright `expect` for waits and assertions.
- ❌ Never use hard-coded waits.
- ✅ Wait for **business-relevant conditions**, not technical ones.
- Handle dynamic elements using retries or polling if required.

### Example
```ts
await expect(contractPage.successToast).toBeVisible();
await contractsTable.waitForRow('Contract 123');
```

---

## Assertions

- Assertions must be **clear, business-focused, and meaningful**.
- Prefer **one strong assertion per meaningful outcome**.
- Always assert **visible results** (status change, toast message, UI state).
- ❌ Do NOT assert internal implementation details or raw selectors.

---

## Fixtures & State Management

- Use fixtures for authentication, user roles, and reusable test data.

```ts
test.use({ storageState: 'manager.json' });
```

- Ensure proper isolation or reset of test state to maintain independence.

---

## Error Handling

- Handle errors only when it adds meaningful context.
- ❌ Do NOT silently swallow errors.
- Failures must be **clear, explicit, and actionable**.

---

## Naming Conventions

- Page classes: `ContractPage`, `LoginPage`
- Component classes: `ApprovalModal`, `ContractsTable`
- Test files: `approve-contract.spec.ts`
- Methods: `approveContract()`, `openContract()`, `login()`
- Use **business terminology**, not technical IDs.

---

## Helpers / Utilities

Helpers are **reusable functions or small utilities** that support tests and Pages but do **not interact with UI directly**.

### Rules for Helpers
- Each helper file or class should focus on **one domain/purpose** (e.g., date, string, validation, data, API).
- Helpers should contain **logic that is NOT screen-specific**, like:
  - Data generation (e.g., generateContractName)
  - Validation (e.g., isValidEmail)
  - Business rules / calculations
  - API calls unrelated to UI
- Helpers should **not** contain selectors, UI interactions, or assertions.
- Helpers should be **functions or static methods** for easy reuse.

### Example Structure
```
/helpers/
  dateHelpers.ts
  stringHelpers.ts
  validationHelpers.ts
  dataHelpers.ts
  apiHelpers.ts
```

### Example Helper
```ts
export function generateContractName(prefix = 'Contract') {
  return `${prefix}-${Date.now()}`;
}
```

---

## Edge Cases & Anti-Patterns

- ❌ Do NOT interact with invisible or disabled elements.
- ❌ Do NOT perform long action chains without intermediate assertions.
- ❌ Do NOT mix business logic with technical UI steps.
- Ensure tests are resilient to minor UI changes (layout, styling, IDs).

---

## Summary / Quick Reference

| Rule | Action |
|------|--------|
| Direct DOM interaction | ❌ Never use `page.click/fill/type` |
| Hard-coded waits | ❌ Never use `waitForTimeout` |
| Interactions | ✅ Use Pages / Components |
| Selectors | ✅ Define once, prefer `data-testid` |
| Assertions | ✅ Business-focused and visible |
| Test duplication | ❌ One test per business flow |
| Test independence | ✅ Always isolated |
| Naming | ✅ Business terminology |
| Helpers | ✅ Domain-specific, no UI, reusable |
| Error handling | ✅ Clear and explicit |

> Any violation of these rules is considered a **project-level defect**.
> MCP must strictly enforce these rules when generating tests.

