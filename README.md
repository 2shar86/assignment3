# LogLens

LogLens is a command-line Python script that counts the records in a CSV log file, either for one log level or for all records. It runs on your own computer.

## Who this is for

This project is written for undergraduate computing students and new technical interns. You should understand basic CSV files and have used a terminal. You do not need any prior experience with LogLens.

## What LogLens does and does not do

- **Does:** read a CSV log file and count records by log level (`INFO`, `WARN` or `ERROR`).
- **Does not:** change the input file. LogLens reads the CSV but never repairs, rewrites or otherwise modifies it.
- **Does not:** diagnose system failures. It reports a count, not a cause.
- **Does not:** send your data anywhere. It does not transmit, upload or store the input data outside your computer.

## Requirements

- Python 3.10 or newer
- A terminal
- A CSV log file with the [required column headers](#input-format)

LogLens uses only the Python standard library, so there is nothing to install with `pip`.

## Quick start

1. Download the repository files and open a terminal in the repository root, the folder that contains `loglens.py`. The [installation guide](docs/INSTALL.md) explains each step.
2. Run LogLens on the sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

3. Check that the output matches:

   ```text
   Records matching ERROR: 2
   ```

On some computers the Python launcher is `python3` or `py` instead of `python`. Use whichever launcher works on your computer.

## Usage

Run all commands from the repository root.

| Option | Required? | Description |
| --- | --- | --- |
| `--file` | Yes | Path to the CSV log file to read. |
| `--level` | No | Count only one level: `INFO`, `WARN` or `ERROR` (uppercase). If you omit it, LogLens counts all records. |
| `--help` | No | Show the valid command-line options. |

Count all records in the sample file:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

To see the valid options at any time, run:

```bash
python loglens.py --help
```

## Input format

LogLens expects a CSV file whose column headers are named exactly:

| Header | Notes |
| --- | --- |
| `timestamp` | Required |
| `level` | Required. Accepted values are `INFO`, `WARN` and `ERROR`. |
| `message` | Required |

An example file is included at `data/sample_logs.csv`.

## Getting help

If something does not work, first check the [troubleshooting section of the installation guide](docs/INSTALL.md#troubleshooting). If the problem continues, open an issue in this repository. Describe what you ran and what happened, and include a short sanitized example if it helps.

**Do not post private or sensitive log data in a public issue.** Remove or replace any sensitive content before sharing an example.
