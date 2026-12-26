# source-links

Links Jira tickets, GitHub issues, and other source refs in a model's answer for [chi](https://github.com/dm1try/samagotchi). The web turns refs into links; other interfaces get a one-line note after the turn. With no sources configured, the bundle does nothing.

```sh
chi bundle install source-links
```

Configure it under `bundles: source-links:` in `config.yml`:

```yaml
bundles:
  source-links:
    sources:
      - name: Jira
        prefix: JIRA
        base_url: https://jira.example.com/browse/
      - name: GitHub
        pattern: '\bGH-(\d+)\b'
        url: 'https://github.com/org/repo/issues/{match}'
        case_insensitive: false
      - name: Issues
        pattern: '(?<![\w/&])(?:(?<repo>[A-Za-z0-9][\w-]*/[\w.-]*\w))?#(?<num>\d+)\b'
        url: 'https://github.com/{repo}/issues/{num}'
        remote: origin
        remote_host: github.com
    max: 10
    note: true
```

With the `Issues` source, `#12` links to this project's GitHub issue and `owner/repo#12` to that repo's. `JIRA-123` and `GH-42` are examples of the Jira and GitHub forms above.

| Setting | Default | Meaning |
|---|---|---|
| `sources` | none | Source patterns and URL templates for refs to link |
| `max` | `10` | Maximum refs in one note line |
| `note` | `true` | Show the note after the turn; `false` keeps only the web links |
| `sources.*.kind` | `issue` | The ref kind shown in the ref menu |
| `sources.*.remote` | `origin` | Git remote used for `{repo}` and `{host}` |
| `sources.*.remote_host` | none | Allowed git host or hosts for remote-derived links |
| `sources.*.case_insensitive` | `false` | Match refs without case |

## Development

```sh
chi bundle check .   # the manifest and its checksums (--fix updates them)
chi bundle test .    # the specs
```

A release is a new `version:` in `manifest.yml` and a tag `v` + that version. chi ships a copy of a tagged version.

MIT license.
