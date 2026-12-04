# LogLens - count records in CSV log files

LogLens is a simple program that counts records in your logs. It is useful for computing students and new technical interns who understand basic CSV files and have used a terminal. You do not need previous experience with LogLens to get started. It counts all records or records at a selected log level. Your data is processed locally and is not uploaded.

## Requirements

LogLens requires Python **3.10 or newer** and only uses the Python standard library. No `pip install` or third-party dependencies are needed.

## Get started

First, get the project files from [GitHub](https://github.com/ducang/cmpt376w-assignment3). For the download and setup steps, see the [installation guide](docs/INSTALL.md). Then open a terminal in the repository root, which is the folder containing `loglens.py`.

The examples use `python`. If your computer uses `python3` or `py` instead, replace `python` with that. Make sure it runs Python 3.10 or newer.

## Using the program

Run the following command from the repository root to count error records in the sample file:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

The software scans your log and counts matching records. It does not fix mistakes, change the input file, or diagnose system failures. You will see a count once it is finished. For this sample, the expected output is:

```text
Records matching ERROR: 2
```

This means that two records have the level `ERROR`. The `--file` argument is required. The `--level` argument is optional; leave it out to count all records. See the [installation guide](docs/INSTALL.md#running-a-check) for more examples.

## Input format

The input should be a CSV file. It must include these exact column headers:

- `timestamp`: when the event occurred.
- `level`: the log level, written as `INFO`, `WARN`, or `ERROR` in uppercase.
- `message`: a description of what happened.

A small example is included in [data/sample_logs.csv](data/sample_logs.csv). Use it to check the expected structure before preparing your own file.

## Questions

If something doesn't work, first check the [troubleshooting steps](docs/INSTALL.md#problems-and-fixes). If you still need help, create a [GitHub issue](https://github.com/ducang/cmpt376w-assignment3/issues). Make sure you describe the problem so somebody can help. Include the command you used and the error message, with private details removed. If an example is needed, share a small, sanitized sample. Do not post complete private logs in a public issue.
