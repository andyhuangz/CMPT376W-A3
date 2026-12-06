# How to install LogLens and use it

These instructions are for intended users. They should work on different machines, but read through the instructions carefully.

## Things you need

* A device that can access the command-line.
* Python 3.10 or newer versions.
* A CSV log file that contains the columns: `timestamp`, `level`, and `message` (exact spelling).

## Getting the program

Get LogLens from the GitHub repository. Look for the green button, download the ZIP, and then extract it into a folder of your decision. Cloning the repository is also a valid alternative. Make sure your terminal directory is at the same level as the `loglens.py` file, which is at the root level of the repository.

To see a list of options, run this command at the repository's root directory:
`python loglens.py --help`

If this runs successfully, that means that the installation was successful.

## Running a check

First, take a CSV file from your system and put it in the data folder. It needs the columns `timestamp`, `level`, and `message` or the tool might fail. Below is an example of running the tool at the root directory:

`python loglens.py --file data/sample_logs.csv --level ERROR`

You can find the example data in the project's data folder. All files you use will not be stored in any way shape or form, so rest assured that your data will be safe.

### Some brief notes

* Accepted log levels are `INFO`, `WARN`, and `ERROR` (all uppercase). The `--level` argument is optional. When omitted, it counts **all** records
* The `--file` argument is **required**. Run commands from the repository root, where `loglens.py` is located. Commands in examples use `python`; on some computers, the Python launcher is `python3` or `py` instead.

## Problems and fixes

If you see a "file not found" error, check to see if the file exists and if you are using the right file path. If the software complains about the CSV, there might be something wrong with the header formatting, so read the setup instructions carefully. If none of this works, open a public GitHub issue and attach a CSV with sensitive data removed beforehand so that the team can investigate. Do not upload files that contain content that you would not want others to see.
