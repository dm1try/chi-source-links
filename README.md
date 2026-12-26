# source-links

Links source refs in a model's answer for [chi](https://github.com/dm1try/samagotchi). The web turns refs into links; other interfaces get a one-line note after the turn. With no sources configured, the bundle does nothing.

```sh
chi bundle install source-links
```

Configure it under `bundles: source-links:` in `config.yml`:

```yaml
bundles:
  source-links:
    sources:
      - name: DEMO
        prefix: DEMO
        base_url: https://example.com/browse/
      - name: ISSUE
        pattern: '\bISSUE-(\d+)\b'
        url: 'https://example.com/issues/{match}'
    max: 10
    note: true
```

| Setting | Default | Meaning |
|---|---|---|
| `sources` | none | Source patterns and URL templates for refs to link |
| `max` | `10` | Maximum refs in one note line |
| `note` | `true` | Show the note after the turn; `false` keeps only the web links |

## Development

```sh
chi bundle check .   # the manifest and its checksums (--fix updates them)
chi bundle test .    # the specs
```

A release is a new `version:` in `manifest.yml` and a tag `v` + that version. chi ships a copy of a tagged version.

MIT license.
