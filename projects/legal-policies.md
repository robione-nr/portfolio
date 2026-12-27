# Legal Policy Management System

![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey)
![MVP](https://img.shields.io/badge/Stable-&nbsp;-green)

I have a lot of ideas I wanted to develop into web assets and each would need a copy of **Terms of Use** and **Privacy Policy** at a minimum. Typically the majority of these clauses are the same or similar between most websites. Instead of managing multiple copies the intention of this project is to manage one.

## Screenshot

![A red dot marks the section. The old sentence is struck through in red and its replacement appears in green.](../assets/legal-policies/policy-diff.webp)

*Simulated unread change in Terms of Service.*

## User Experience

- A red dot indicates an unread or modified document.
- Once the start and end of a section is visible to the user the unread attribute is removed. Once that is true for the document the parent link will no longer have a dot.
- Changes published to the terms or policy will present the dot on the main link and any diffs, which are stylized for `+` and `-`. Upon return the diffs will not be presented to the user.
- The user can peruse the version changes is they so wish through the UI.

## Quick Examples

```sh
policyctl impact --clause core.privacy.retention
```
Indicates which sites would be impacted by changes to the **Data Retention** clause of the **Privacy Policy**.

```sh
policyctl build --site <website-name> --kind {privacy, ...}
```
Build a complete policy for an asset from a JSON template for review, approval and publish.

## Architecture

- Git tracks the Markdown clauses.
- A YAML list selects shared and site-specific sections for each document.
- A Python compiler saves versioned snapshots and generates static HTML.


- Each site serves its own copy, even if the compiler is offline.
- JavaScript adds inline comparisons and saves reading progress in browser `localStorage`.
- MySQL is in place for and terms or policies that need recorded acknowledgement.
- A variety of JSON data and metadata files maintain the clause, title, copy, etc. 
