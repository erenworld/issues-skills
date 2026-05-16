# Prompt: Transform Bug Reports to GitHub Issues Script

Use this prompt when you have bug report markdown files and need to create a script that files GitHub issues for the `paradedb/drizzle-paradedb` repository.

---

## Task

Given bug report files describing issues in the Drizzle-ParadeDB integration, create a bash script that files verified, well-documented GitHub issues.

## Input Files

The bug report files contain:
- Bug descriptions with TypeScript/SQL reproducers
- Root cause analysis
- File paths and line numbers
- Any test or investigation notes (ignore internal meta info)

## Output

A bash script named `create_bug_issues.sh` that creates GitHub issues with `gh issue create`.

## Process Steps

### 1. Verify Bug Reproducibility

**First, spawn a sub-agent to verify each bug:**
- Clone the repo and run `pnpm install`
- Start the ParadeDB container: `pnpm db:setup`
- Test all reproducers on the current codebase using `pnpm test` or writing minimal scripts
- Document exact observed behavior (not "throws error" — get exact error messages and stack traces)
- Identify which bugs are already fixed
- Use `/tmp/drizzle-paradedb-test/` for any temp work

**Exclude bugs that are already fixed from the script.**

### 2. Verify GitHub Labels

**Spawn a sub-agent to:**
- Fetch all available labels:
  ```
  curl -s "https://api.github.com/repos/paradedb/drizzle-paradedb/labels?per_page=100" | jq -r '.[].name'
  ```
  (do NOT use `gh api` or `gh label list` as they may not work in sandboxed environments)
- Return the complete list of valid label names
- Only use labels that actually exist in the repo

### 3. Find ParadeDB / Drizzle Documentation

**Spawn a sub-agent to:**
- For any claim about ParadeDB or Drizzle behavior, find official documentation
- Search https://docs.paradedb.com and https://orm.drizzle.team/docs for relevant pages
- Extract direct quotes from documentation
- Return URL + quote for each behavioral claim

Common documentation pages:
- https://docs.paradedb.com/documentation/getting-started/environment (getting started / Drizzle setup)
- https://docs.paradedb.com/documentation/full-text/index (BM25 index creation)
- https://docs.paradedb.com/documentation/full-text/search (full-text search queries)
- https://docs.paradedb.com/documentation/full-text/scoring (BM25 scoring)
- https://docs.paradedb.com/documentation/full-text/highlighting (snippet/highlight)
- https://docs.paradedb.com/documentation/hybrid/search (hybrid search)
- https://docs.paradedb.com/documentation/faceted/search (faceted search)
- https://orm.drizzle.team/docs/custom-types (Drizzle custom types)
- https://orm.drizzle.team/docs/sql (Drizzle raw SQL helpers)

### 4. Write the Script

Create `create_bug_issues.sh` with these requirements:

#### Script Structure
```bash
#!/bin/bash
set -e

REPO="paradedb/drizzle-paradedb"
OWNER="paradedb"
REPO_NAME="drizzle-paradedb"

# NOTE: paradedb/drizzle-paradedb does not currently use GitHub issue types
# (no GraphQL `issueTypes` API on this repo), so BUG_TYPE_ID and set_issue_type
# are commented out below. Uncomment if the repo adds issue type support in future.

# echo "Fetching Bug issue type ID..."
# BUG_TYPE_ID=$(gh api graphql -f query='
# {
#   repository(owner: "'"$OWNER"'", name: "'"$REPO_NAME"'") {
#     issueTypes(first: 20) {
#       nodes {
#         id
#         name
#       }
#     }
#   }
# }' --jq '.data.repository.issueTypes.nodes[] | select(.name == "Bug") | .id')
#
# if [ -z "$BUG_TYPE_ID" ]; then
#     echo "ERROR: Could not find 'Bug' issue type. Exiting."
#     exit 1
# fi
# echo "Found Bug type ID: $BUG_TYPE_ID"

# set_issue_type() {
#     local issue_number="$1"
#     local issue_node_id
#     issue_node_id=$(gh api graphql -f query='
#     {
#       repository(owner: "'"$OWNER"'", name: "'"$REPO_NAME"'") {
#         issue(number: '"$issue_number"') {
#           id
#         }
#       }
#     }' --jq '.data.repository.issue.id')
#
#     if [ -n "$issue_node_id" ]; then
#         gh api graphql -f query='
#         mutation {
#           updateIssue(input: {
#             id: "'"$issue_node_id"'",
#             issueTypeId: "'"$BUG_TYPE_ID"'"
#           }) {
#             issue {
#               number
#               issueType { name }
#             }
#           }
#         }' --silent
#         echo "  Set issue #$issue_number type to Bug"
#     else
#         echo "  WARNING: Could not get node ID for issue #$issue_number"
#     fi
# }

create_issue() {
    local title="$1"
    local body="$2"
    local labels="$3"

    if [ -n "$labels" ]; then
        issue_url=$(gh issue create --repo "$REPO" --title "$title" --body "$body" --label "$labels")
    else
        issue_url=$(gh issue create --repo "$REPO" --title "$title" --body "$body")
    fi
    issue_number=$(echo "$issue_url" | grep -oE '[0-9]+$')
    echo "Created issue #$issue_number: $issue_url"
    # set_issue_type "$issue_number"  # Uncomment if issue types are enabled on this repo
    sleep 2  # Rate limiting
}
```

#### Issue Format

Each issue should follow this structure:

```markdown
## Description
[One sentence describing what happens]

## Reproducer
```ts
import { ... } from "drizzle-paradedb";

// Minimal TypeScript/Drizzle code that demonstrates the bug
// Expected: [what should happen]
// Actual:   [what actually happens, including exact error if any]
```

[If there's a thrown error, include an "## Error" section with exact output]

[If claiming ParadeDB or Drizzle behavior, add:]
Per [ParadeDB documentation](URL): "Direct quote from docs"

[File path inline with description:]
`src/path/to/file.ts:line-numbers` - Brief explanation of root cause.

---
*This issue was found while working on drizzle-paradedb support.*
```

#### Content Guidelines

**DO:**
- Be concise and factual
- Use "drizzle-paradedb" or "ParadeDB" (not internal project names)
- Include exact error messages and stack traces in code blocks
- Link to ParadeDB/Drizzle documentation with direct quotes where relevant
- Put file paths inline: `` `src/index.ts:42` - Description ``
- Use valid labels only (verified to exist)
- Show the contrast: `// Expected: X` vs `// Actual: Y`

**DON'T:**
- Number bugs in titles (no "Bug #3")
- Mention internal investigation details or test campaigns
- Use judgmental words: "critical", "severe", "corruption", "impact"
- Say "this may be fixed" — verify first and exclude if fixed
- Say "throws an error" — include the actual error message
- Add "Verification Status" sections
- Have code blocks with only comments and no actual code
- Use redundant "Expected/Actual/Observed" sections when already shown in reproducer

#### Label Selection

Use only labels verified to exist in `paradedb/drizzle-paradedb`. Likely candidates based on the repo:
- `bug`
- `enhancement`
- `documentation`
- `question`
- `good first issue`
- `help wanted`

Always verify with the curl command in step 2 — do not guess.

Use empty string `""` (and omit `--label`) if no appropriate label exists.

#### Quoting

Use single-quoted heredoc-style for issue bodies:
```bash
create_issue \
"Issue Title Here" \
'## Description
One sentence about the bug.

## Reproducer
```ts
const result = await db
  .select()
  .from(posts)
  .where(paradedbSearch(posts.id, { query: { term: { field: "title", value: "test" } } }));
// Expected: returns matching rows
// Actual:   Error: column "paradedb_score_bm25" does not exist
```

`src/queries.ts:87` - Score column is referenced before the index alias is set.

---
*This issue was found while working on drizzle-paradedb support.*' \
"bug"
```

### 5. Script Summary

End script with:
```bash
echo "=== All issues created successfully ==="
echo "Summary: N verified issues filed"
echo "Note: X bugs were found to be already fixed and excluded"
```

## Example Issue Transformation

**Input (from bug report):**
```
## Bug: BM25 score column missing in joined queries

When doing a `.select()` with a join alongside a `withScore()` call,
the query throws "column paradedb_score_bm25 does not exist".

File: src/queries.ts:87-92
Reproducer:
  const result = await db.select().from(posts)
    .leftJoin(authors, eq(posts.authorId, authors.id))
    .where(paradedbSearch(posts.id, { query: ... }))
    .orderBy(withScore());
```

**Output (in script):**
```bash
create_issue \
"BM25 Score Column Not Found When Using withScore() in Joined Queries" \
'## Description
Calling `withScore()` in a query that includes a join causes a PostgreSQL error because the score column alias is not available in the joined query context.

## Reproducer
```ts
const result = await db
  .select()
  .from(posts)
  .leftJoin(authors, eq(posts.authorId, authors.id))
  .where(paradedbSearch(posts.id, { query: { term: { field: "title", value: "hello" } } }))
  .orderBy(withScore());
// Expected: rows ordered by BM25 score
// Actual:   error: column "paradedb_score_bm25" does not exist
```

Per [ParadeDB documentation](https://docs.paradedb.com/documentation/full-text/scoring): "The score is accessed via the `paradedb.score()` function, which must be referenced correctly in the query context."

`src/queries.ts:87-92` - The score alias is not propagated into subquery scope when a join is present.

---
*This issue was found while working on drizzle-paradedb support.*' \
"bug"
```

## Quality Checklist

Before finalizing the script, verify:

- [ ] All bugs tested and reproducible on current codebase (`pnpm db:setup && pnpm test`)
- [ ] Fixed bugs excluded from script
- [ ] All error messages are exact (not "throws an error")
- [ ] All ParadeDB/Drizzle behavioral claims have documentation links
- [ ] All labels verified to exist via the GitHub API
- [ ] No bug numbers in titles or bodies
- [ ] No internal investigation notes in issue bodies
- [ ] File paths integrated inline, not as separate sections
- [ ] Concise descriptions without redundancy
- [ ] `set_issue_type` / GraphQL issue type code is commented out (not active for this repo, but preserved for future use)
- [ ] Script is executable: `chmod +x create_bug_issues.sh`

## Running the Script

```bash
./create_bug_issues.sh
```

The script will:
1. Create each issue via `gh issue create`
2. Apply appropriate labels
3. Print issue URLs as created
4. Rate limit with 2-second delays
5. Report summary at end
