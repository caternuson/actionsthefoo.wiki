#  Add Release Assets 1

* Use the `release` event trigger. [more info](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#release)
* Use the `action-gh-release` action. [more info](https://github.com/softprops/action-gh-release)

```
name: Release Action Test

on:
  release:
    types: [published]

jobs:
  release-job:
    name: Release Job
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repo
        uses: actions/checkout@v2
      - name: Build
        run: ls -alp > out.txt
      - name: Release
        uses: softprops/action-gh-release@v1
        with:
          files: out.txt
```
