The checklist is for maintainers to use for review before merging pull requests.

1. Spaces in file name should use a dash, e.g. `my-new-guide.md`
    ```bash
    for i in *; do mv "$i" "${i//_/-}"; done
    ```
2. File names should be undercase, e.g. `my-new-guide.md`
    ```bash
    for f in *; do mv "$f" "$f.tmp"; mv "$f.tmp" "`echo $f | tr "[:upper:]" "[:lower:]"`"; done
    ```
3. Include yaml front matter
    ```
    ---
    layout: default
    title: Leadership Toolkit
    parent: Spark Cell 101
    nav_order: 1
    ---
    ```
4. Always Merge rather than Rebase to preserve the contributor's commit(s).
