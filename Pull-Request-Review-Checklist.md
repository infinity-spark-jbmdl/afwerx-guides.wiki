# Pull Request Review Checklist

The checklist is for maintainers to use for review before merging pull requests.

1. Replace spaces in file name with a dash, e.g. `my-new-guide.md`
2. File names should be undercase, e.g. `my-new-guide.md`
3. Include yaml front matter
    ```
    ---
    layout: default
    title: Leadership Toolkit
    parent: Spark Cell 101
    nav_order: 1
    ---
    ```
4. Always Merge rather than Rebase to preserve the contributors commit.