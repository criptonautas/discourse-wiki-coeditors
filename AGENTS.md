# Wiki Co-editors — agent guide

Rules for anyone changing this repo, people and AI agents alike. Org-wide
conventions (README, licenses, commits) are in the [contributing guide](https://github.com/criptonautas/.github/blob/main/CONTRIBUTING.md).

## Checks

```bash
pnpm install && pnpm lint          # eslint, prettier, stylelint, types
discourse_theme rspec .            # system specs against a real Discourse
```

CI runs both. Screenshots in `docs/screenshots/` come from
`spec/system/screenshots_spec.rb` via Actions → Screenshots; update that spec
when the UI changes.

## Things that are easy to get wrong

- The list is built from `/posts/{id}/revisions/{n}.json`, one request per
  revision, capped by `max_revisions` (at most 40, under core's 50 requests per IP per
  10 seconds) and read from the most recent backwards. Anything that adds requests per post
  belongs in a plugin, not here.
- Where core's Documentation plugin sends `doc_editors` with the post (simple mode
  only, experimental), the list comes from it with no requests. It has no edit counts.
- Wiki edit history is public whatever `edit_history_visible_to_public` says,
  which is why anonymous visitors see the list. Keep a spec for it.
- `excluded_users` only hides names; revisions stay visible in the history modal.
  Don't describe it as removal.
- No spinner and no error block: on failure or with no co-authors the component
  renders nothing.
