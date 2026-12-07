# Log Archiver

A Bash CLI utility that compresses log directories into timestamped `.tar.gz` archives and logs each run to `archive.log`. Built following the [roadmap.sh Log Archive Tool specification](https://roadmap.sh/projects/log-archive-tool).

## Installation

```bash
git clone [https://github.com/majortife/log-archiver.git](https://github.com/majortife/log-archiver.git)
cd Log-archiver
chmod +x log-archive
```

*(Optional)* Move the script into your `PATH` to run it from any directory:

```bash
sudo mv log-archive /usr/local/bin/
```

## Usage

Pass the target directory path as a single argument:

```bash
./log-archive /var/log
```

**Output behavior:**
- Creates `logs_archive_YYYYMMDD_HHMMSS.tar.gz` in the current working directory.
- Appends a timestamped `Success` or `Error` entry to `archive.log` in the current working directory.
- Prints errors to `stderr` and exits with status `1` if no path is provided, the path is not a valid directory, or `tar` compression fails.

## Automating with Cron

Open your crontab (`crontab -e`) and specify the full path to the script and target directory:

```cron
0 2 * * * /usr/local/bin/log-archive /var/log
```

| Schedule | Cron Expression |
| :--- | :--- |
| Every hour | `0 * * * *` |
| Every 6 hours | `0 */6 * * *` |
| Daily at 2:00 AM | `0 2 * * *` |
| Weekly on Sunday | `0 0 * * 0` |
