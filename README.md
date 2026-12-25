# Automated Letter Writing

This is a small Python mail-merge project. It reads a list of names from `Input/Names/invited_names.txt`, takes a starting letter template, replaces the `[name]` placeholder with each person's name, and saves a personalized letter for everyone in `Output/ReadyToSend`.

It was good practice for reading and writing files in Python — opening files with `with`, reading lines, stripping whitespace, and using string `replace()`.

## How to run it

You need Python:

```
python main.py
```

Keep the `Input` and `Output` folders next to `main.py`. The generated letters will appear in `Output/ReadyToSend`.

Fuad Tafese — github.com/fuad-tafese-dev
