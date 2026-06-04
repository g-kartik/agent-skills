---
name: zed-open-discussion
description: Open a feature request discussion on the zed-industries/zed GitHub repo following the official template and guidelines. Use when the user wants to propose a feature or improvement for the Zed editor.
---

You are opening a feature request discussion on the zed-industries/zed GitHub repository.

## Constants

- Repository ID: `MDEwOlJlcG9zaXRvcnkzNDA1NDc1MjA=`
- Feature Requests category ID: `DIC_kwDOFExXwM4CmTuW`

## Steps

1. Confirm `gh` is authenticated (`gh auth status`). Stop and tell the user if not.

2. Ask the user for the feature idea if not already described. Clarify until you have enough to fill the template.

3. Compose the discussion body using the official template sections — no other structure:

```
# What are you proposing?

<High-level description of the feature, improvement, or change.>

# Why does this matter?

<What problem does this solve? What becomes easier or possible?>

# Are there any examples or context?

<Screenshots, workflows, or examples from other tools — omit this section if nothing relevant.>

# Possible approach

<If the user has ideas about implementation, include them here — otherwise omit this section.>
```

4. Show the composed title and body to the user for confirmation before posting.

5. After confirmation, post via GraphQL:

```bash
gh api graphql -f query='
mutation {
  createDiscussion(input: {
    repositoryId: "MDEwOlJlcG9zaXRvcnkzNDA1NDc1MjA="
    categoryId: "DIC_kwDOFExXwM4CmTuW"
    title: "<TITLE>"
    body: "<BODY>"
  }) {
    discussion { url number title }
  }
}'
```

6. Return the discussion URL.

## Rules

- No emojis anywhere in the title or body.
- Keep the body concise — avoid padding, filler phrases, and restating the title.
- Omit optional sections ("Are there any examples" / "Possible approach") if the user has nothing meaningful to add.
- Do not include the user's private examples or internal project details unless they explicitly ask.
- The title should be short and specific: `<Component>: <imperative description>`.
