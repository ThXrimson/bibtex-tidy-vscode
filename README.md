# bibtex-tidy

`bibtex-tidy` is a Visual Studio Code extension based on [FlamingTempura/bibtex-tidy](https://github.com/FlamingTempura/bibtex-tidy/) that helps you clean up and format your BibTeX files. It automatically sorts entries and fields, removes duplicates, and makes your `.bib` files more readable and consistent.

## Features

- One-click formatting for `.bib` files
- Automatic sorting of entries and fields
- Duplicate entry removal
- Customizable sorting rules
- Option to keep or remove specific fields
- Command palette and context menu support
- And more features support by [FlamingTempura/bibtex-tidy](https://github.com/FlamingTempura/bibtex-tidy/)

## Requirements

- Visual Studio Code 1.100.0 or higher

## Extension Settings

In `settings.json`, put the formatting options under `bibtex-tidy.options`. Set the default formatter under `[bibtex]` to apply it to BibTeX files.

```json
{
  "[bibtex]": {
    "editor.defaultFormatter": "Xrimson.bibtex-tidy"
  },
  "bibtex-tidy.options": {
    "sort": true,
    "removeDuplicateFields": true,
    "sortFields": true
  }
}
```

Open a `.bib` file and run **Format Document** from the Command Palette to apply these settings.

---

## License

This project is licensed under the MIT License.

It uses the following third-party libraries:

- [bibtex-tidy](https://github.com/FlamingTempura/bibtex-tidy) (MIT License)
- [diff](https://github.com/kpdecker/jsdiff) (BSD 3-Clause License)

See [LICENSE](./LICENSE) for details.

---

**Enjoy using bibtex-tidy!**
