# 🔖 Bkmrks v0.5.6

🔖 Bkmrks helps you to manage your bookmarks.

## Installation

You can install directly in your `pip`:
```shell
pip install bkmrks
```

With uv, you can install the CLI with `uv tool install bkmrks` or run it with `uvx bkmrks`.

## Quick start

Run this in the directory where you want to keep your bookmarks.

```shell
bkmrks render
```

Open `public/index.html` to see the sample page. Edit `catalogs/index.yaml` or use the CLI to add a bookmark.

```shell
bkmrks add https://example.com
```

Use `bkmrks load bookmarks.html -c imported` to import links from an HTML file into a catalog named `imported`. Importing replaces the selected catalog. Both `add` and `load` render the site automatically.

`bkmrks --help` lists all commands. Use `bkmrks add --help` for the options and defaults of a specific command.

## Bookmark directory

`BKMRKS_DIR_ROOT` sets the base directory for catalogs, templates, and generated pages. It defaults to the current working directory. To use a different directory, create it first.

```shell
mkdir -p "$HOME/my-bookmarks"
BKMRKS_DIR_ROOT="$HOME/my-bookmarks" bkmrks render
```

To reuse the setting across commands, export it in your shell or add `BKMRKS_DIR_ROOT=/absolute/path/to/my-bookmarks` to your `.env` file. Shell settings take precedence. Relative paths resolve from the directory where you run the CLI.

Rendering creates the following directories under the root as needed.

- `catalogs/` stores the YAML bookmark catalogs. On a fresh root, Bkmrks creates a sample `catalogs/index.yaml` that you can edit.
- `templates/` contains the HTML, CSS, and JavaScript you can customize. Bkmrks copies in any missing default files.
- `public/` contains the generated site. Bkmrks replaces the generated files on each render.

## See Also

- Github: https://github.com/bouli/bkmrks
- PyPI: https://pypi.org/project/bkmrks/

## License
This package is distributed under the [MIT license](https://opensource.org/license/MIT).
