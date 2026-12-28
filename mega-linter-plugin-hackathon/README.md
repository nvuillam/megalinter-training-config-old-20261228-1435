# mega-linter-plugin-hackathon

MegaLinter plugin that reports each line containing `HACKATHON-TODO`, with `grep`
(linter key `HACKATHON_TODO`). It needs MegaLinter v11 or the beta.

```yaml
PLUGINS:
  - https://raw.githubusercontent.com/nvuillam/megalinter-training-config/<commit sha>/mega-linter-plugin-hackathon/hackathon.megalinter-descriptor.yml
# The bad test files of the plugin contain the marker on purpose
HACKATHON_TODO_FILTER_REGEX_EXCLUDE: "/tests/bad/"
```

Pin the URL to a commit, not to `main`. Native mode does not support it on Windows.
