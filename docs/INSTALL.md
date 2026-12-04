# How to set up LogLens and use it

These instructions are for computing students and new technical interns who understand basic CSV files and have used a terminal. They explain how to get the project files and run LogLens. For an overview of what the program does, see the [README](../README.md).

## Things you need

* Python **3.10 or newer**. LogLens only uses the Python standard library. No `pip install` or third-party dependencies are needed.
* A network connection to download the project files from GitHub.
* A CSV file containing logs from your computer or a work system, or the included [sample file](../data/sample_logs.csv).

The examples use `python`. If your computer uses `python3` or `py` instead, replace `python` with that. Make sure it runs Python 3.10 or newer.

## Getting the program

Get LogLens from the [GitHub repository](https://github.com/ducang/cmpt376w-assignment3):

1. Select **Code**, then **Download ZIP**.
2. Extract the downloaded ZIP.
3. Open a terminal and change to the extracted folder containing `loglens.py`. This is the **repository root**, which also contains the `data` and `docs` folders.

If you have already cloned the repository, use the cloned folder containing `loglens.py` instead. Run all commands below from this folder so the sample file path points to the correct location.

Run this command to see the available options:

```bash
python loglens.py --help
```

## Running a check

First, use the included sample file so you can compare your result with the expected output. LogLens needs the exact column headers `timestamp`, `level`, and `message`. The sample already has this structure.

To count all records in the sample, run:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

This means that the sample contains six records. To count only error records, add the optional `--level` argument:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

For your own files, replace `data/sample_logs.csv` with the path to your CSV file. A relative path starts from the repository root, where you run the command. The `--file` argument is required. If you include `--level`, use `INFO`, `WARN`, or `ERROR` in uppercase; otherwise, all records are counted.

This will print the count when the check is over. LogLens does not modify the input file or diagnose system failures. You can find the example data in [data/sample_logs.csv](../data/sample_logs.csv) and the column descriptions in the [README](../README.md#input-format).

## Problems and fixes

If you see a "file not found" error, check that you are running the command from the repository root and that the path after `--file` points to an existing file. If Python cannot find `loglens.py`, check that you are in the folder containing that script.

If the software complains about the CSV, check that the header row includes `timestamp`, `level`, and `message`, with the same spelling and capitalization. If a command-line argument is rejected, compare your command with the examples above or run `python loglens.py --help`. Remember that log levels are uppercase.

If the terminal does not recognize `python`, check that Python 3.10 or newer is available and whether your computer uses `python3` or `py` instead.

If none of this works, open a [GitHub issue](https://github.com/ducang/cmpt376w-assignment3/issues). Describe what you expected, what happened, and the command and error message involved. Remove private details before posting. If data is needed to explain the problem, share only a small, sanitized example. Do not attach complete private logs to a public issue.
