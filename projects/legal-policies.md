# Legal Policy Management System

![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey)
![MVP](https://img.shields.io/badge/MVP-&nbsp;-blue)

I built this to maintain common clauses once and publish each website’s policies independently. Apex Digital and DexaNearMe share a data retention clause. Only DexaNearMe needs to explain how location searches work.

I also wanted to see exactly what changed whenever a site updated its terms.

![A red dot marks the section. The old sentence is struck through in red and its replacement appears in green.](../assets/legal-policies/policy-diff.webp)

*Simulated update to the Apex Digital Terms of Service.*

## Reading an update

A red dot marks unread sections. On your first visit, that’s the whole document. On later updates, use the arrow keys, buttons or a swipe to jump between edits. A **−** marks deletions and a **+** marks additions.

Each dot clears once you’ve seen both ends of its section. After you finish, reload for a clean copy. **Version history** lets you compare releases again.

## Updating a shared clause

Here’s how I find every policy that uses the retention clause, then build a draft for just one site.

```sh
policyctl impact --clause core.privacy.retention
policyctl build --site dexanearme --kind privacy
```

The first command lists both sites. The second builds a preview for DexaNearMe. Nothing goes live until I review and publish it.

## Architecture

Git tracks the Markdown clauses. A YAML list selects shared and site-specific sections for each document. A Python compiler saves versioned snapshots and generates static HTML. Each site serves its own copy, even if the compiler is offline. JavaScript adds inline comparisons and saves reading progress in the browser.
