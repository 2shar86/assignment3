# Installing and Running LogLens

This guide walks you through getting LogLens and running it on a CSV log file. It is written for readers who have used a terminal but have not used LogLens before. For an overview of what LogLens does, see the [README](../README.md).

LogLens has no installation step beyond downloading the repository files. It uses only the Python standard library, so you do not need `pip` or any other package.

## Before you begin

You need:

- Python 3.10 or newer
- A terminal
- Your own CSV log file with the headers `timestamp`, `level` and `message` (only needed for [Step 5](#step-5-run-loglens-on-your-own-file))

## Step 1: Check your Python version

In a terminal, run:

```bash
python --version
```

The version must be 3.10 or newer. If `python` is not recognized, try `python3` or `py` instead. Use the launcher that works for every command in the rest of this guide.

## Step 2: Download the repository files

1. Open the project's page on GitHub.
2. Select **Code**, then **Download ZIP**.
3. Extract the ZIP file to a folder you can find again.

## Step 3: Open a terminal in the repository root

The repository root is the folder that contains `loglens.py` and the `data` folder. Use `cd` to move into it:

```bash
cd path/to/repository-folder
```

If you do not see `loglens.py` in that folder, move into the subfolder that does contain it. Run every command in this guide from the repository root.

## Step 4: Run LogLens on the sample file

Run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count all records instead, leave out `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

## Step 5: Run LogLens on your own file

1. Check that your CSV file has the column headers `timestamp`, `level` and `message`, spelled exactly like this.
2. Check that the log levels are `INFO`, `WARN` or `ERROR` in uppercase.
3. Run the command with the path to your file:

   ```bash
   python loglens.py --file path/to/your-log.csv --level ERROR
   ```

`--file` is required. `--level` is optional. If you leave it out, LogLens counts all records. LogLens only reads your file; it does not change it, and it does not send your data anywhere.

To see the valid options, run:

```bash
python loglens.py --help
```

## Troubleshooting

| What you see | What to check |
| --- | --- |
| `python` is not recognized | Try `python3` or `py`, and confirm that your Python version is 3.10 or newer. |
| LogLens cannot find `loglens.py` | Make sure your terminal is in the repository root, the folder that contains `loglens.py`. |
| LogLens cannot find your CSV file | Check the path after `--file`. Paths are relative to the repository root unless you give a full path. |
| The result is not what you expected | Check that your headers are exactly `timestamp`, `level` and `message`, and that levels are uppercase `INFO`, `WARN` or `ERROR`. |
| You are unsure which options are valid | Run `python loglens.py --help`. |

## Getting help

If these checks do not solve the problem, open an issue in this repository. Describe what you ran and what happened, and include the command you used. If an example would help, share a short, sanitized excerpt of a few lines.

**Do not post private or sensitive log data in a public issue.** Remove or replace any sensitive content before sharing an example.
