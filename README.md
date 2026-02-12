# File Path Parser Challenge

**Time estimate:** 30-45 minutes

## Context

This parser extracts file operations from AI coding assistant output. The AI outputs lines like:
```
→ Read src/App.tsx
← Edit src/components/Button.tsx
← Create tests/new-test.ts
```

The parser identifies the operation type (`read_file`, `edit_file`, `create_file`) and extracts the file path.

**The Problem:** It fails when filenames contain spaces, quotes, or special characters.

## Your Task

Fix the `parseFileOperation()` function in `src/parser.ts` to handle these edge cases:

1. **Filenames with spaces** (quoted):
   - `← Edit "src/my component.tsx"` → should extract `src/my component.tsx`
   - `→ Read 'src/helper functions.ts'` → should extract `src/helper functions.ts`

2. **Escaped quotes in filenames**:
   - `← Edit "src/file\"with\"quotes.tsx"` → should extract `src/file"with"quotes.tsx`
   - `← Edit 'src/user\'s profile.tsx'` → should extract `src/user's profile.tsx`

3. **Mixed quotes**:
   - `← Edit "src/'special'.tsx"` → should extract `src/'special'.tsx`

4. **Special characters** (parentheses, brackets, Unicode):
   - `← Edit "src/utils (legacy)/helper.ts"` → should extract `src/utils (legacy)/helper.ts`
   - `← Edit "src/[id]/page.tsx"` → should extract `src/[id]/page.tsx`
   - `← Edit "src/файл.tsx"` → should extract `src/файл.tsx`

## Definition of Done

- [ ] All tests in `tests/parser.test.ts` pass
- [ ] Existing functionality preserved (unquoted filenames still work)
- [ ] Code is clean and well-commented
- [ ] No external dependencies added (use only built-in JavaScript/TypeScript)

## Getting Started

```bash
# Install dependencies
npm install

# Run tests (many will fail initially)
npm test

# Run tests in watch mode
npm run test:watch
```

## Current Implementation

The current regex patterns in `src/parser.ts`:
- Arrow format: `/^[\u2190<]\s*(?:Edit|Write|Create)\s+(.+)$/i`
- Legacy format: `/(?:Writing|Editing)\s+['"]?([^\s'"]+)['"]?/i`

**Problem:** `[^\s'"]+` stops at the first space or quote, so quoted filenames are truncated.

## Hints

<details>
<summary>Click to reveal hints (try solving first!)</summary>

1. **Quoted strings:** Match opening quote, capture everything until matching closing quote
2. **Escaped quotes:** Handle `\"` and `\'` inside quoted strings
3. **Fallback:** If no quotes, match until end of line (like current behavior)
4. **Regex groups:** Use capturing groups to extract just the filename (without quotes)
5. **Test incrementally:** Fix one test group at a time

Example regex pattern structure:
```javascript
// Match either:
// - Quoted string: "..." or '...'
// - Unquoted string: non-whitespace characters
/(?:"([^"\\]*(?:\\.[^"\\]*)*)"|'([^'\\]*(?:\\.[^'\\]*)*)'|(\S+))/
```

</details>

## Constraints

- **Time limit:** 30-45 minutes
- **No external libraries:** Use only built-in JavaScript/TypeScript features
- **Preserve existing behavior:** Unquoted filenames must still work
- **All tests must pass:** Run `npm test` to verify

## Submission

1. Fork this repository (or clone and create your own repo)
2. Fix the `parseFileOperation()` function
3. Ensure all tests pass: `npm test`
4. Commit your changes
5. Share the repository link or create a pull request

## Notes

- You can use AI tools (ChatGPT, Claude, etc.) but please add a comment explaining your approach
- Focus on correctness first, then optimize if time permits
- If you get stuck, implement partial solution and document what's missing

## Tech Stack

- **Language:** TypeScript
- **Test Framework:** Vitest
- **Node.js:** 20+

---

**Good luck!** 🚀

This challenge is part of the [agiens/join](https://github.com/agiens/join) coding challenges.
