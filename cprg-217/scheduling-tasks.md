## Scripting

### Scheduling Automated Tasks

---

### Topics

- Scheduling automated tasks across platforms (**Windows Task Scheduler**, **Linux cron**, and **systemd timers**)
- Understanding and using **command exit codes**
- Preparing scripts for reliable **unattended execution**
- Capturing output and error logs for troubleshooting

---

### Scheduling Automated Tasks

- Scheduling automated tasks is a fundamental aspect of system administration, allowing users and administrators to ensure that critical processes such as backups, updates, maintenance scripts, and custom workflows run reliably and on time.

- Two of the most widely used tools for task automation are **Windows Task Scheduler** and the **Linux Cron job**.

---

### What is Windows Task Scheduler

- Task Scheduler is a built-in Windows utility that allows users to automate the execution of programs, scripts, and various tasks at specific intervals or specific events.
- It simplifies the process of running repetitive tasks, managing background processes, and scheduling maintenance activities on a computer.

---

### Windows Task Scheduler

- Task Scheduler works by creating tasks that contain the details of the actions to be performed.
- The Task Scheduler does so by monitoring whatever criteria you choose (referred to as triggers) and then executing the tasks when those criteria are met.
- Some examples of tasks that you can use the Task Scheduler to execute are: starting an application; sending an email message; or displaying a message box.

---

### Windows Task Scheduler Triggers

- When a specific system event occurs.
- At a specific time.
- At a specific time on a daily/weekly/monthly/day-of-week schedule.
- When the computer enters an idle state.
- When the task is registered.
- When the system is booted.
- When a user logs on.
- When a Terminal Server session changes state.

---

### Windows Task Scheduler Interface

![task-scheduler](./scheduling-tasks.assets/task-scheduler.webp)

---

### Task Scheduler - How To

- [How to check scheduled tasks in Windows](https://www.digitalcitizen.life/first-steps-working-task-scheduler/)

-  [How to create a new task in Task Scheduler](https://www.backup4all.com/how-to-create-a-new-task-using-windows-task-scheduler-kb.html)

- [Create an automated task using Task Scheduler](https://www.windowscentral.com/how-create-automated-task-using-task-scheduler-windows-10)

---

### What Is a Cron Job?

- A **Cron Job** is a Linux program that allows users to schedule the execution of a piece of software, often in the form of a shell script or a compiled executable.
- Cron is typically used when you have a task that needs to be run on a fixed schedule, and/or to automate repetitive tasks like downloading files or sending emails.

---

### crontab Features

- **Automate repetitive tasks:** System maintenance, backups, updates, and custom scripts can be scheduled.
- **Flexible scheduling:** Tasks can be run at virtually any time interval—every minute, hour, day, week, or month.
- **User-specific:** Each user can have their own crontab, enabling personalized automation.

---

### Cron Job Schedule Syntax

- A basic crontab entry looks something like this, with the cron job schedule first, followed by the command to run:

```shell
*    *    *    *    *   /home/user/bin/somecommand.sh
|    |    |    |    |            |
|    |    |    |    |    Command or Script to execute
|    |    |    |    |
|    |    |    | Day of week(0-6 | Sun-Sat)
|    |    |    |
|    |    |  Month(1-12)
|    |    |
|    |  Day of Month(1-31)
|    |
|   Hour(0-23)
|
Min(0-59)
```

---

### Cron Job Schedule Example

- To run the script `/home/user/scripts/backup.sh` every day at 2:30 AM:

```shell
30 2 * * * /home/user/scripts/backup.sh
```

[Online editor for cron schedule expressions](https://crontab.guru/)

---

### Crontab Entries

- Once cron is running, it checks for crontab entries in the following files every minute:
  - `/etc/crontab`
  - `/var/spool/cron/crontabs/$USER (where $USER is the currently logged-in user)`

---

### Crontab Commands

- `crontab -e` : Edit your user’s crontab file.
- `crontab -l` : List your current crontab entries.
- `crontab -r` : Remove your current crontab.

---

### Run Cron Job at Boot Time

- Use special directive called `@reboot`. It will run once, at startup after [Linux reboot command](https://www.cyberciti.biz/faq/linux-reboot-command/).
- First, run crontab command `sudo crontab -e`. Add the jobs to be started at startup to crontab.

```
@reboot  /path/to/job
@reboot  /path/to/shell.script
@reboot  /path/to/command arg1 arg2

# Add 300 seconds deplay before the job executes.
@reboot sleep 300 && /home/wwwjobs/clean-static-cache.sh
```

---

### Use Cases for `@reboot`

- Data backup scripts. In addition to running these scripts on reboot, you can use crontab to schedule them at other times of the day as well.
- Log File Maintenance. Linux has tons of log files, some will continue to grow and can end up strangling your server for space. It’s a good idea to get ahead of this and regularly compress your log files, initiate new ones, and perhaps even delete a few that are no longer required.

---

### Use Cases for `@reboot`

- System information collection
  - Linux kernel version. Use `uname -r` to verify the system is running the expected release, especially after updates.
  - Root directory usage. Use `df -h /` to confirm sufficient disk space.
  - Service status. Use `systemctl` to ensure critical daemons are running.
  - Network connectivity. Use `ip a` or `ping` to confirm network interfaces are operational.

---

### Common Cron Job Errors

- Scheduling Errors. It’s not difficult to make a mistake with the cron syntax. Use the [crontab.guru](https://crontab.guru/) website to verify that your syntax is correct.
- Disk Space. Your script can be incredibly resilient, yet when system resources are depleted, no amount of resilience is going to help your cron job run successfully. To prevent this, stay on top of monitoring your servers for metrics like available disk space, available memory, and sufficient open files.

---

### Common Cron Job Errors

- Environment Variables. Your shell script runs fine from the command line but fails in cron. Cron doesn't load variables from files like .bashrc or .bash_profile, so variables like $USER are undefined. Hard-code variable values or manually source files like `.bashrc` in your script.
- Job Overlap. A cron script running every minute may fail to finish on time due to external variables, spawning multiple instances and draining resources. Use lock files to ensure only one instance runs.

---

### What are `systemd` Timers?

- **`systemd` timers** are the modern Linux alternative to `cron`, built directly into `systemd` (used by Ubuntu, RHEL, Debian, and Fedora).
- Instead of one line in a crontab, a `systemd` timer uses **two paired unit files**:
  1. **`.service` unit:** Defines *what* command or script to run.
  2. **`.timer` unit:** Defines *when* to trigger that service.

---

### List `systemd` Timers

![systemd-timers-list](./scheduling-tasks.assets/systemd-timers-list.webp)

---

### `cron` vs. `systemd` Timers

<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>cron</th>
      <th>systemd Timers</th>
    </tr>
  </thead>
  <tbody style="font-size: 0.75em;">
    <tr>
      <td>Setup complexity</td>
      <td>Simple one-line entry (crontab -e)</td>
      <td>Two unit files (.service + .timer)</td>
    </tr>
    <tr>
      <td>Granularity</td>
      <td>Minimum 1 minute</td>
      <td>Down to the second (or sub-second)</td>
    </tr>
    <tr>
      <td>Missed runs (VM off)</td>
      <td>Skipped until next schedule</td>
      <td>Can catch up with Persistent=true</td>
    </tr>
    <tr>
      <td>Logging</td>
      <td>Manual redirection (&gt;&gt; file 2&gt;&amp;1)</td>
      <td>Automatic via journalctl</td>
    </tr>
    <tr>
      <td>Dependencies</td>
      <td>None built-in</td>
      <td>Can wait for network or services (After=)</td>
    </tr>
  </tbody>
</table>

- **Rule of thumb**: Use `cron` for quick user-level scripts; use `systemd` timers for production system services.

---

### Understanding Command Exit Codes

- Every command or script returns a numeric **exit code** (0 to 255) when it finishes:
  - **`0`** : Success
  - **Nonzero (`1` to `255`)** : Failure (different codes can distinguish error types, such as `1` for runtime error or `2` for invalid arguments)
- Check the previous command's exit code immediately:

```bash
# Linux / macOS (Bash)
ls /nonexistent
echo $?          # 2

# Windows PowerShell
$LASTEXITCODE
```

---

### Setting Exit Codes in Bash Scripts

- Never let a failed script silently return `0`!
- Send error messages to **standard error (`>&2`)** and stop with a nonzero exit code (`exit 1`):

```bash
DATA_FILE="$BASE_DIR/data/servers.txt"

if [ ! -r "$DATA_FILE" ]; then
    echo "$(date '+%F %T') ERROR: Cannot read $DATA_FILE" >&2
    exit 1
fi

# Print success and exit 0 only after the report is created
echo "$(date '+%F %T') INFO: Report saved to $REPORT_FILE"
exit 0
```

---

### Chaining Commands with Exit Codes

- Shells and scheduled jobs use exit codes to decide what runs next:
  - **`cmd1 && cmd2`** : Run `cmd2` **only if** `cmd1` succeeds (exit `0`).
  - **`cmd1 || cmd2`** : Run `cmd2` **only if** `cmd1` fails (nonzero exit).

```bash
# Create folder and run backup only if mkdir succeeds
mkdir -p "$REPORT_DIR" && /bin/bash "$BASE_DIR/daily-report.sh"

# Log an alert if the script returns a nonzero exit code
/bin/bash "$BASE_DIR/daily-report.sh" || echo "Report job failed!" >&2
```

---

### What Changes in Unattended Execution?

- A script that works in your terminal often fails under `cron` or Task Scheduler because **nobody is at the keyboard**:
  - **Different working directory:** `cron` typically starts in `$HOME`, not inside your script's folder.
  - **Minimal environment:** `.bashrc` is not loaded; `$PATH` is short (often just `/usr/bin:/bin`).
  - **No interactive input:** Commands like `read` or confirmation prompts hang or fail immediately.
  - **No visible screen:** Anything printed without log redirection is lost (or emailed locally).

---

### The Relative-Path Trap

- Suppose `daily-report.sh` uses relative paths (`data/servers.txt` and `reports/`):

```bash
# Works from inside the folder:
cd "$HOME/activity7"
./daily-report.sh             # Finds data/servers.txt and reports/

# FAILS from anywhere else (even with the script's full path!):
cd "$HOME"
"$HOME/activity7/daily-report.sh"
# Error: reports/report-....txt: No such file or directory
```

- Calling a script by its absolute path does **not** change the shell's current working directory!

---

### The Relative-Path Trap

![relative-path-trap](./scheduling-tasks.assets/relative-path-trap.webp)

---

### Hardening for Unattended Execution

- **Use absolute paths:** Define one `BASE_DIR="/home/student/activity7"` variable and derive all paths from it.
- **Quote all path variables:** Always use `"$DATA_FILE"`, `"$REPORT_DIR"`, and `"$REPORT_FILE"`.
- **Validate prerequisites:** Check `[ -r "$DATA_FILE" ]` and create output folders with `mkdir -p "$REPORT_DIR"`.
- **Eliminate prompts:** Never use `read` or interactive confirmations.
- **Report clearly:** Send errors to `>&2` with `exit 1`, and print success only after work finishes.

---

### Dynamic Script Directory Discovery

- Instead of hardcoding `BASE_DIR="/home/student/activity7"`, a Bash script can discover its own folder automatically:

```bash
BASE_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

DATA_FILE="$BASE_DIR/data/servers.txt"
REPORT_DIR="$BASE_DIR/reports"
```

- Now the script works from any directory, even if you move or rename the project folder later!

---

### Capturing Output and Errors

- Every Linux process has two output streams:
  - **File Descriptor `1` (`stdout`):** Normal output messages.
  - **File Descriptor `2` (`stderr`):** Error and diagnostic messages.
- Test output redirection manually **before** adding a job to `cron`:

```bash
/bin/bash "/home/student/activity7/daily-report.sh" \
    >> "/home/student/activity7/logs/cron.log" 2>&1
```

- **`>>`** appends `stdout` without erasing prior logs.
- **`2>&1`** sends `stderr` into the same log file.
- **Note:** The `logs/` parent directory must already exist (`>>` cannot create missing folders).

---

### Merge Output Streams

![merge-output-streams](./scheduling-tasks.assets/merge-output-streams.webp)

---

### Why Redirection Order Matters

- Bash evaluates redirections **from left to right**:
  ```bash
  # CORRECT: Redirect FD 1 to file first, then point FD 2 to FD 1 (the file)
  /bin/bash "/home/student/activity7/daily-report.sh" >>
    "/home/student/activity7/logs/cron.log" 2>&1
  
  # WRONG: Points FD 2 to the old stdout BEFORE redirecting FD 1 to the file!
  /bin/bash "/home/student/activity7/daily-report.sh" 2>&1 >>
    "/home/student/activity7/logs/cron.log"
  ```

- Always write **`>> "/path/to/file.log" 2>&1`** so errors are never lost.

---

### Troubleshooting Scheduled Jobs

- When a scheduled job fails to produce output, follow a systematic diagnosis flow:
  1. Check `crontab -l` for typos in paths or schedule expressions.
  2. Inspect your captured log file (`tail -n 20 logs/cron.log`) for `stderr` messages like `No such file or directory` or `Permission denied`.
  3. Test the exact command from `crontab` manually from `/tmp` or `$HOME`.
  4. Verify the fix on the next scheduled run, then **remove any temporary `* * * * *` test entries**.

---

### Key Takeaways

- **Windows Task Scheduler**, **Linux `cron`**, and **`systemd` timers** automate recurring tasks across platforms.
- **Exit codes (`0` = success, nonzero = failure)** tell shells, schedulers, and administrators whether an unattended job succeeded.
- Reliable **unattended scripts** require absolute paths, quoted variables, input checks, and zero interactive prompts.
- Always capture both stdout and stderr with **`>> "/abs/path/log" 2>&1`** so failures leave clear troubleshooting evidence.
- Test redirection manually before scheduling, and always clean up temporary test jobs with `crontab -l`.

---

### Sources:

- https://www.lenovo.com/ca/en/glossary/task-scheduler/
- [How to create a new task using Windows Task Scheduler](https://www.backup4all.com/how-to-create-a-new-task-using-windows-task-scheduler-kb.html)
- [Create an automated task using Task Scheduler](https://www.windowscentral.com/how-create-automated-task-using-task-scheduler-windows-10)
- https://cronitor.io/guides/cron-jobs
- https://docs.passwork.pro/crontab-basics
- https://crontab.guru/
- [Systemd Timers: Alternative to cron on Linux](https://linuxblog.io/systemd-timers-alternative-cron-linux/)
- [systemd.timer — Timer unit configuration](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
