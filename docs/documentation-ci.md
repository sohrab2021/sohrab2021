# Documentation CI (proposed workflow)

The GitHub App used to prepare the improvements pull request does not
have permission to create files under `.github/workflows/`, so the
workflow below could not be committed directly (issue #12). To activate
it, save the YAML block as `.github/workflows/docs.yml` on the branch
(or grant the app the workflows permission and re-run).

It verifies that all README translations exist and that internal
Markdown links resolve. External links are intentionally not checked,
so temporary outages of third-party sites cannot fail the build.

```yaml
name: Documentation checks

on:
  pull_request:
    paths:
      - "**/*.md"
      - ".github/workflows/docs.yml"
  push:
    branches: [main]
    paths:
      - "**/*.md"
      - ".github/workflows/docs.yml"

permissions:
  contents: read

jobs:
  docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Verify README translations exist
        run: |
          missing=0
          for f in README.md README.fa.md README.de.md README.ar.md README.es.md README.fr.md README.hi.md README.pt.md README.ru.md README.zh-CN.md; do
            if [ ! -f "$f" ]; then echo "Missing $f"; missing=1; fi
          done
          exit $missing

      - name: Check internal Markdown links
        run: |
          python3 - <<'PY'
          import os, re, sys, urllib.parse
          link_re = re.compile(r'\[[^\]]*\]\(([^)]+)\)')
          broken = []
          for root, dirs, files in os.walk('.'):
              if '.git' in dirs:
                  dirs.remove('.git')
              for name in files:
                  if not name.endswith('.md'):
                      continue
                  path = os.path.join(root, name)
                  with open(path, encoding='utf-8', errors='ignore') as fh:
                      text = fh.read()
                  for target in link_re.findall(text):
                      target = target.strip().strip('<>')
                      if not target or target.startswith(('#', 'http://', 'https://', 'mailto:')):
                          continue
                      target = urllib.parse.unquote(target.split('#')[0].split(' ')[0])
                      if not target:
                          continue
                      resolved = os.path.normpath(os.path.join(root, target))
                      if not os.path.exists(resolved):
                          broken.append(f'{path} -> {target}')
          if broken:
              print('Broken internal links:')
              print('\n'.join(broken))
              sys.exit(1)
          print('All internal Markdown links resolve.')
          PY
```
