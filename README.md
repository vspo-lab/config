# vspo-lab/config

Use the shared Renovate preset in `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>vspo-lab/config//renovate/default"]
}
```

Keep the file name in the reference. Ending it at `//renovate` loads this
repository's own configuration.

[The preset](renovate/default.json) schedules updates on weekdays from
10:00 to 22:00 in Tokyo and limits concurrent PRs to five. npm releases
wait seven days. Security alerts bypass the wait and schedule.
Pin updates and non-major type definitions can merge automatically.
To require manual review, set `pin.automerge` to false and end
`packageRules` with `{"matchPackageNames":["*"],"automerge":false}`.

Run the [CI checks](.github/workflows/validate-config.yml) locally.
Before merging, verify the resolved policy with a Renovate dry run in
each consumer. The validator does not resolve remote references.
