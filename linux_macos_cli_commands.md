# Linux & macOS CLI Command Reference

A categorized reference of common command-line tools for Linux and macOS.
Legend: **[L]** = Linux only, **[M]** = macOS only, **[L/M]** = both (may differ slightly in flags/behavior — GNU vs BSD).

Each command includes one classical **best-practice example** worth memorizing as an idiom.

---

## 1. Navigation & File/Directory Management

| Command | Description | Best Practice / Example |
|---|---|---|
| `pwd` | Print the current working directory. | Use `pwd -P` in scripts to resolve symlinks to the real physical path, avoiding surprises when a linked directory moves. |
| `cd` | Change the current directory. | Use `cd -` to jump back to the previous directory instantly when bouncing between two locations. |
| `ls` | List directory contents. | Alias `ls -lah` as your default listing — long format, hidden files, human-readable sizes, all in one habit. |
| `mkdir` | Create a new directory. | Always use `mkdir -p a/b/c` to create nested directories in one call without erroring if parents don't exist. |
| `rmdir` | Remove an empty directory. | Prefer `rmdir` over `rm -r` for directories you *expect* to be empty — it fails loudly if it isn't, preventing accidental data loss. |
| `rm` | Remove files or directories. | Run `rm -i` (or alias `rm` to it) for interactive confirmation, and always `ls` the glob first before `rm -rf` on a wildcard. |
| `cp` | Copy files or directories. | Use `cp -a` to preserve permissions, timestamps, and symlinks when cloning a directory tree (e.g., backups). |
| `mv` | Move or rename files/directories. | Use `mv -n` (no-clobber) when scripting moves into a shared directory, so you never silently overwrite an existing file. |
| `touch` | Create an empty file or update its timestamp. | Use `touch -d "2 hours ago" file` to backdate a timestamp for testing time-based logic (e.g., `find -newer`). |
| `ln` | Create hard or symbolic links. | Prefer `ln -s $(pwd)/target linkname` (absolute path) over a relative one so the symlink still resolves if accessed from elsewhere. |
| `tree` | Display directory structure as a tree. | Use `tree -L 2 -I 'node_modules|.git'` to get a readable, shallow project overview without noise directories. |
| `stat` | Show detailed file/inode metadata. | Use `stat -c '%Y' file` (Linux) / `stat -f '%m' file` (macOS) to grab a raw epoch mtime for scripting comparisons. |
| `file` | Determine the type of a file based on its content. | Run `file *` before processing unknown downloaded files — never trust a file extension alone. |
| `basename` | Strip directory and suffix from a file path. | Use `basename "$path" .tar.gz` to strip both the path and a known extension in one step. |
| `dirname` | Strip the filename, returning only the directory path. | Combine with `cd "$(dirname "$0")"` at the top of a script so it always runs relative to its own location. |
| `realpath` | Resolve a path to its absolute, canonical form. | Use `realpath --relative-to=. path` to convert an absolute path into a clean relative one for output/logging. |
| `readlink` | Print the target of a symbolic link. | Use `readlink -f path` to fully resolve a chain of nested symlinks down to the real file. |
| `open` **[M]** | Open a file/directory/URL with the default macOS app. | Use `open .` to instantly reveal the current terminal directory in Finder. |
| `xdg-open` **[L]** | Open a file or URL with the default Linux application. | Use `xdg-open .` in scripts as a cross-desktop-environment way to launch the file manager, instead of hardcoding `nautilus`/`dolphin`. |
| `mktemp` | Create a temporary file or directory safely. | Use `tmpfile=$(mktemp)` and `trap 'rm -f "$tmpfile"' EXIT` so scratch files are always cleaned up, even on script failure. |

---

## 2. Viewing & Editing File Contents

| Command | Description | Best Practice / Example |
|---|---|---|
| `cat` | Print and concatenate file contents. | Avoid the "Useless Use of Cat" — pipe directly (`grep foo file`) instead of `cat file \| grep foo`. |
| `less` | View file contents one screen at a time. | Use `less` (not `cat`) for any file whose length you don't know — it loads instantly even on huge files since it doesn't read the whole thing upfront. |
| `more` | Simple pager to view file contents page by page. | Prefer `less` over `more` whenever available — `less` allows backward scrolling; `more` is a legacy fallback for minimal systems. |
| `head` | Show the first N lines of a file. | Use `head -n 20 file` to quickly sanity-check a large CSV's header/columns before writing a full parser. |
| `tail` | Show the last N lines of a file. | Use `tail -f /var/log/syslog` to live-monitor a growing log file in real time. |
| `nano` | Simple, beginner-friendly terminal text editor. | Use `nano -w file` to disable line-wrapping when editing config files where line breaks matter. |
| `vim` / `vi` | Powerful modal terminal text editor. | Learn `:%s/old/new/g` (global substitute) — the single most valuable Vim command for quick in-editor find/replace. |
| `emacs` | Extensible, highly customizable terminal/GUI editor. | Use `emacs -nw` to force nowindow (terminal-only) mode when editing over SSH without X11 forwarding. |
| `wc` | Count lines, words, and bytes/characters in a file. | Use `wc -l < file` (input redirection, not `wc -l file`) to get just the number with no filename appended — cleaner for scripting. |
| `diff` | Compare two files line by line and show differences. | Use `diff -u file1 file2` to produce unified-diff output, the standard format for patches and code review. |
| `cmp` | Compare two files byte by byte. | Use `cmp -s file1 file2 && echo identical` in scripts — the `-s` flag suppresses output and just sets the exit code. |
| `xxd` | Display or edit a file as a hex dump. | Use `xxd file \| head` to inspect a binary file's magic bytes/header when `file` gives an ambiguous answer. |
| `od` | Dump a file in octal, hex, or other formats. | Use `od -c file` to reveal invisible characters (tabs, non-breaking spaces) that are silently breaking a script. |
| `column` | Format input into aligned, readable columns. | Pipe CSV-like data through `column -t -s,` to instantly render it as a readable aligned table in the terminal. |

---

## 3. Searching & Finding

| Command | Description | Best Practice / Example |
|---|---|---|
| `find` | Search for files/directories by name, type, size, date, etc. | Use `find . -name "*.log" -mtime +30 -delete` to safely prune old files — but always run without `-delete` first to preview matches. |
| `locate` | Quickly find files by name using a prebuilt filesystem index. | Run `sudo updatedb` first if a recently created file doesn't show up — `locate`'s index is only as fresh as its last update. |
| `which` | Show the full path of an executable found in `PATH`. | Use `which -a python3` to reveal *every* matching binary in `PATH`, exposing version conflicts between environments. |
| `whereis` | Locate a binary, its source, and man pages. | Use `whereis -b cmd` to get just the binary path when you don't need the man-page/source locations too. |
| `grep` | Search text for lines matching a pattern. | Use `grep -rn "pattern" .` as your default recursive search — `-n` gives line numbers so you can jump straight to the match. |
| `egrep` / `grep -E` | Search using extended regular expressions. | Prefer `grep -E` over the deprecated `egrep` binary, which some distros no longer ship. |
| `fgrep` / `grep -F` | Search for a fixed string (no regex interpretation). | Use `grep -F` when searching for a literal string containing regex metacharacters (like `.` or `[`) to avoid escaping headaches. |
| `mdfind` **[M]** | Spotlight-based file search from the command line. | Use `mdfind -name filename` for a near-instant filesystem-wide search that beats `find /` for speed on macOS. |
| `mdls` **[M]** | Display Spotlight metadata attributes for a file. | Use `mdls -name kMDItemWhereFroms file` to see the download-source URL macOS quarantines with a downloaded file. |

---

## 4. Text Processing

| Command | Description | Best Practice / Example |
|---|---|---|
| `sed` | Stream editor for filtering and transforming text. | Use `sed -i.bak 's/foo/bar/g' file` — the `.bak` suffix creates a backup automatically (required on macOS/BSD sed, optional on GNU). |
| `awk` | Pattern-scanning and text-processing language. | Use `awk '{print $1, $3}' file` to extract specific whitespace-delimited columns — the classic "quick and dirty" data-wrangling one-liner. |
| `sort` | Sort lines of text. | Use `sort -k2,2n file` to numerically sort by the second field specifically, rather than sorting the whole line as text. |
| `uniq` | Report or filter out repeated (adjacent) lines. | Always pipe through `sort` first: `sort file \| uniq -c` — `uniq` only collapses *adjacent* duplicate lines. |
| `cut` | Extract columns/fields from each line of text. | Use `cut -d',' -f1,3 file.csv` to pull specific comma-delimited fields without pulling in `awk`. |
| `tr` | Translate or delete characters from input. | Use `tr -s ' '` to squeeze repeated spaces into one when normalizing messy whitespace in text output. |
| `paste` | Merge lines of files side by side. | Use `paste -d, file1 file2` to zip two column files into a single CSV, line by line. |
| `join` | Join lines of two files on a common field. | Sort both inputs first (`join <(sort a) <(sort b)`) — `join` requires sorted input on the join key to work correctly. |
| `split` | Split a file into smaller pieces. | Use `split -l 10000 bigfile.csv part_` to break a huge file into manageable chunks for parallel processing. |
| `tee` | Read from stdin and write to both stdout and a file simultaneously. | Use `command \| tee output.log` to watch a long-running command's output live while also saving it to a file. |
| `xargs` | Build and execute commands from standard input. | Use `find . -name "*.tmp" -print0 \| xargs -0 rm` — the `-print0`/`-0` pairing safely handles filenames with spaces/newlines. |
| `jq` | Parse, filter, and transform JSON on the command line. | Use `curl -s api.example.com \| jq '.data[].id'` as the standard pattern for extracting fields straight from an API response. |
| `fold` | Wrap each line of text to a specified width. | Use `fold -s -w 80 file` (the `-s` breaks at spaces, not mid-word) to reflow long lines for terminal-width readability. |
| `expand` / `unexpand` | Convert tabs to spaces / spaces to tabs. | Use `expand -t 4 file` to normalize tabs to 4 spaces before diffing files that mix indentation styles. |
| `printf` | Format and print text/data according to a format string. | Prefer `printf '%s\n' "$var"` over `echo "$var"` for reliably printing variables that might start with a dash or contain escape sequences. |
| `echo` | Print text or variables to standard output. | Use `echo "$var"` (always double-quoted) to prevent word-splitting and glob expansion on the variable's contents. |

---

## 5. Permissions, Ownership & Security

| Command | Description | Best Practice / Example |
|---|---|---|
| `chmod` | Change file/directory permissions. | Use symbolic mode `chmod u+x script.sh` instead of numeric `chmod 777` — it changes only the bit you intend, without clobbering existing group/other permissions. |
| `chown` | Change file/directory owner (and optionally group). | Use `chown -R user:group dir/` after copying files in as root, so the new owner can actually read/write them. |
| `chgrp` | Change the group ownership of a file/directory. | Use `chgrp -R shared-team dir/` combined with `chmod g+s dir` (setgid) so new files created inside inherit the group automatically. |
| `umask` | View or set the default permission mask for new files. | Set `umask 027` in your shell profile on shared/multi-user servers so new files default to no access for "other" users. |
| `sudo` | Execute a command with superuser (root) privileges. | Use `sudo -l` to check exactly what a user is permitted to run before granting broader access than necessary. |
| `su` | Switch to another user account. | Prefer `sudo -u user command` over `su - user` for a single command — it avoids opening a whole new persistent login shell. |
| `passwd` | Change a user's password. | Run `passwd -S username` (Linux) to check password status (locked/expired) before troubleshooting a login issue. |
| `chmod +x` | Common pattern to make a script executable. | Always run `chmod +x script.sh` right after writing a new shell script — a top cause of "permission denied" for first-time script runs. |
| `ssh-keygen` | Generate SSH public/private key pairs. | Use `ssh-keygen -t ed25519 -C "you@example.com"` — Ed25519 is the modern, faster, more secure default over legacy RSA-2048. |
| `gpg` | Encrypt, decrypt, and manage keys/signatures. | Use `gpg --armor --export you@example.com` to export a public key in a portable, copy-pasteable ASCII format. |
| `openssl` | Toolkit for TLS/SSL and general cryptographic operations. | Use `openssl x509 -in cert.pem -noout -dates` to quickly check a certificate's expiration date before it silently lapses. |
| `security` **[M]** | Command-line interface to the macOS Keychain. | Use `security find-generic-password -s "service" -w` to script retrieval of a stored secret instead of hardcoding credentials in files. |
| `csrutil` **[M]** | Manage System Integrity Protection (SIP) status. | Only run `csrutil disable` from Recovery Mode when absolutely required (e.g., kernel debugging) — always re-enable it afterward to keep the system hardened. |
| `spctl` **[M]** | Manage Gatekeeper security policies for app execution. | Use `spctl --assess --verbose app.app` to verify an app's code-signing status instead of blindly disabling Gatekeeper system-wide. |

---

## 6. Process & Job Management

| Command | Description | Best Practice / Example |
|---|---|---|
| `ps` | Display a snapshot of currently running processes. | Use `ps aux \| grep [n]ginx` — bracketing the first letter excludes the `grep` command itself from matching its own process. |
| `top` | Interactive real-time view of running processes and resource usage. | Press `M` inside `top` to sort by memory usage (or `P` for CPU) when hunting down a resource-hungry process. |
| `htop` | Enhanced, interactive version of `top`. | Use htop's `F4` filter to instantly narrow the process list by name instead of scrolling through hundreds of rows. |
| `kill` | Send a signal to a process by PID. | Try `kill -15 PID` (SIGTERM, graceful) first, and reach for `kill -9` (SIGKILL, forceful) only if the process refuses to exit. |
| `killall` | Kill processes by name rather than PID. | Use `killall -i processname` to get an interactive per-process confirmation prompt before mass-killing anything matching by name. |
| `pkill` | Kill processes matching a name/pattern. | Use `pkill -f "python.*worker.py"` to match against the full command line, not just the process name, for precision targeting. |
| `pgrep` | List PIDs of processes matching a name/pattern. | Use `pgrep -l pattern` to sanity-check exactly *which* processes would be killed before piping the result into `kill`. |
| `nice` | Start a process with a modified scheduling priority. | Use `nice -n 19 heavy_batch_job.sh` to run a background CPU-heavy task at the lowest priority so it doesn't starve interactive work. |
| `renice` | Change the priority of an already-running process. | Use `renice -n 10 -p PID` to deprioritize a runaway process on the fly, without having to kill and restart it. |
| `jobs` | List background/suspended jobs in the current shell. | Run `jobs -l` to see PIDs alongside job numbers, so you can `kill` a specific backgrounded job directly. |
| `fg` | Bring a background job to the foreground. | Use `fg %2` to resume a specific numbered job in the foreground when multiple jobs are running. |
| `bg` | Resume a suspended job in the background. | After hitting `Ctrl+Z` to suspend a long task, run `bg` to keep it running in the background instead of blocking your shell. |
| `nohup` | Run a command immune to hangups, so it survives logout. | Use `nohup long_task.sh > output.log 2>&1 &` to run a task that outlives your SSH session, with output safely captured. |
| `disown` | Remove a job from the shell's job table. | After backgrounding a process with `&`, run `disown` so it won't receive a `SIGHUP` when the parent shell exits. |
| `wait` | Wait for background processes to complete. | Use `wait $pid1 $pid2` after launching parallel background jobs so your script blocks until all of them finish. |
| `time` | Measure how long a command takes to execute. | Use `time command` to sanity-check a script's real-world runtime before optimizing — measure first, then optimize. |
| `watch` **[L]** | Repeatedly run a command and show live-updating output. | Use `watch -n 2 -d 'df -h'` to poll disk usage every 2 seconds with changed values highlighted (`-d`). |
| `screen` | Terminal multiplexer for persistent/detachable sessions. | Use `screen -S name` to start a named session, and `screen -r name` to reattach — never lose a long-running remote task to a dropped SSH connection. |
| `tmux` | Modern terminal multiplexer for persistent/detachable sessions. | Use `tmux new -s work` / `tmux attach -t work` — the modern standard replacement for `screen`, with better pane/window management. |
| `launchctl` **[M]** | Manage macOS launchd services/daemons. | Use `launchctl list \| grep name` to check whether a background daemon/agent is actually loaded before debugging why it "isn't running." |
| `systemctl` **[L]** | Manage systemd services. | Use `systemctl status service` before restarting anything — it shows recent log lines that often reveal the root cause immediately. |
| `service` **[L]** | Start/stop/manage system services (SysV-style). | Prefer `systemctl` on modern distros; use `service name status` only on older/legacy systems that still rely on SysV init. |

---

## 7. System Information & Monitoring

| Command | Description | Best Practice / Example |
|---|---|---|
| `uname` | Print system/kernel information. | Use `uname -a` at the start of any bug report or support request — kernel/arch details are the first thing you'll be asked for. |
| `hostname` | Show or set the system's hostname. | Use `hostname -I` (Linux) to quickly grab the machine's primary IP address without parsing `ifconfig`/`ip` output. |
| `uptime` | Show how long the system has been running plus load averages. | Check `uptime`'s load average against your CPU core count — a load consistently above the core count signals real contention. |
| `whoami` | Print the current effective username. | Use `whoami` inside scripts to branch logic when a script might be run as root vs. a regular user. |
| `who` | Show who is currently logged into the system. | Run `who` on a shared server before a maintenance reboot to check who else is actively logged in. |
| `w` | Show logged-in users and what they're doing. | Use `w` instead of `who` when you also need to see each user's current running command/idle time. |
| `id` | Display user and group IDs for the current or specified user. | Use `id username` to confirm exact group memberships before debugging a permissions-denied issue. |
| `date` | Display or set the system date and time. | Use `date -u +"%Y-%m-%dT%H:%M:%SZ"` to generate an unambiguous UTC ISO-8601 timestamp for logs, instead of local time. |
| `cal` | Display a calendar in the terminal. | Use `cal -3` to show the previous, current, and next month side by side for quick date-range planning. |
| `df` | Report filesystem disk space usage. | Run `df -h` regularly on servers — a filesystem hitting 100% is one of the most common causes of mysterious application failures. |
| `du` | Estimate disk usage of files/directories. | Use `du -sh */ \| sort -rh \| head` to instantly find which subdirectories are eating the most disk space. |
| `free` **[L]** | Display amount of free and used memory. | Use `free -h` and judge memory pressure by the "available" column, not "free" — Linux uses free RAM for disk cache by design. |
| `vm_stat` **[M]** | Report virtual memory statistics. | Watch the "Pages free" vs "Pages paged out" counts in `vm_stat` to detect real memory pressure on macOS beyond just Activity Monitor's summary. |
| `lscpu` **[L]** | Display detailed CPU architecture information. | Run `lscpu` to check core/thread count before setting `-j` parallelism flags in build tools like `make` or `ninja`. |
| `sysctl` | Read/write kernel state and system configuration parameters. | Use `sysctl -a \| grep param` to inspect current kernel tunables before changing anything in `/etc/sysctl.conf`. |
| `system_profiler` **[M]** | Report detailed hardware and software system configuration. | Use `system_profiler SPHardwareDataType` for a quick, scriptable hardware summary (model, chip, memory) instead of opening "About This Mac." |
| `dmesg` **[L]** | Print kernel ring buffer messages. | Run `dmesg -T \| tail -50` (human-readable timestamps) right after a crash or USB device issue to see the kernel's raw account of what happened. |
| `lsof` | List open files and the processes that opened them. | Use `lsof -i :8080` to instantly find which process is holding a port before a "port already in use" error blocks your server start. |
| `env` | Display or run a command with modified environment variables. | Use `env -i command` to run a command with a completely clean environment, useful for reproducing "works on my machine" bugs. |
| `printenv` | Print environment variables. | Use `printenv VAR_NAME` to check a single variable's value without dumping the entire environment. |
| `nproc` **[L]** | Print the number of available processing units. | Use `make -j$(nproc)` to automatically parallelize a build across all available CPU cores. |
| `sw_vers` **[M]** | Show macOS product/version/build information. | Run `sw_vers -productVersion` in install scripts to branch logic for OS-version-specific behavior. |

---

## 8. Networking

| Command | Description | Best Practice / Example |
|---|---|---|
| `ping` | Test network connectivity/reachability to a host. | Use `ping -c 4 host` (bounded count) in scripts — an unbounded `ping` will run forever and hang automation. |
| `curl` | Transfer data to/from a URL. | Use `curl -sSL -o file url` — silent but still show errors (`-sS`), and follow redirects (`-L`), the standard safe-download combo. |
| `wget` | Download files from the web. | Use `wget -c url` to resume an interrupted download instead of restarting it from scratch. |
| `ssh` | Securely log into or execute commands on a remote host. | Set up `~/.ssh/config` host aliases (`Host myserver` / `HostName ...`) so you type `ssh myserver` instead of long connection strings. |
| `scp` | Securely copy files between hosts over SSH. | Prefer `rsync -avz` over `scp -r` for directories — it resumes interrupted transfers and only re-sends changed data. |
| `rsync` | Efficiently sync files/directories locally or remotely. | Always test with `rsync -avzn` (dry-run) first before an `rsync --delete` sync, to preview exactly what would be deleted. |
| `sftp` | Interactive secure file transfer over SSH. | Use `sftp -b batchfile user@host` to script a sequence of remote file operations non-interactively. |
| `netstat` | Display network connections, routing tables, and interface statistics. | Use `netstat -tulnp` (Linux) to list listening TCP/UDP ports with their owning process in one view. |
| `ss` **[L]** | Modern, faster replacement for `netstat`. | Use `ss -tulnp` — functionally similar to `netstat -tulnp` but far faster on systems with many open sockets. |
| `ifconfig` | Display/configure network interfaces. | Prefer the modern `ip addr` on Linux; use `ifconfig` mainly on macOS/BSD, where it remains the standard tool. |
| `ip` **[L]** | Modern tool to show/manipulate routing, devices, and interfaces. | Use `ip addr show` as the modern Linux replacement for `ifconfig` — it's the actively maintained tool going forward. |
| `dig` | Query DNS name servers for domain information. | Use `dig +short domain` for clean, script-friendly output instead of `dig`'s full verbose default. |
| `nslookup` | Query DNS to resolve hostnames/IP addresses. | Prefer `dig` for scripting (more consistent, parseable output); use `nslookup` for quick interactive one-off checks. |
| `host` | Simple DNS lookup utility. | Use `host domain` for the fastest one-line lookup when you don't need `dig`'s full detail. |
| `traceroute` | Trace the network path packets take to reach a host. | Use `traceroute -n host` to skip reverse-DNS lookups on each hop, dramatically speeding up the trace. |
| `nc` (netcat) | Read/write raw data over network connections. | Use `nc -zv host port` as a lightweight, dependency-free way to test whether a specific port is open and reachable. |
| `nmap` | Scan networks/hosts for open ports and services. | Only scan hosts/networks you own or have explicit authorization to test — use `nmap -sV host` for a basic authorized service-version scan. |
| `arp` | Display or modify the ARP cache. | Use `arp -a` to list known devices on the local network segment when troubleshooting IP conflicts. |
| `route` | View or modify the IP routing table. | Prefer `ip route` on modern Linux; use plain `route -n` mainly for quick legacy/macOS routing-table checks. |
| `networksetup` **[M]** | Configure network settings from the CLI. | Use `networksetup -listallnetworkservices` to see exact service names before scripting Wi-Fi/DNS changes with this tool. |
| `airport` **[M]** | Manage/inspect Wi-Fi interface settings. | Use the airport utility's `-s` scan option to list nearby SSIDs and signal strength when diagnosing Wi-Fi connectivity from the CLI. |

---

## 9. Compression & Archiving

| Command | Description | Best Practice / Example |
|---|---|---|
| `tar` | Archive multiple files into one; combine with `-z`/`-j` for compression. | Use `tar -czvf archive.tar.gz dir/` to create, and `tar -xzvf archive.tar.gz` to extract — the single most memorized command-flag combo in Unix. |
| `gzip` / `gunzip` | Compress/decompress files using the gzip algorithm. | Use `gzip -k file` to keep the original file (gzip deletes the source by default after compressing). |
| `zip` / `unzip` | Create/extract `.zip` archives. | Use `zip -r archive.zip dir/` for recursive directory zipping — the go-to format for cross-platform sharing with Windows users. |
| `bzip2` / `bunzip2` | Compress/decompress files using bzip2. | Reach for `bzip2` over `gzip` when you need a noticeably higher compression ratio and can tolerate slower compression speed. |
| `xz` / `unxz` | Compress/decompress files using the xz algorithm. | Use `tar -cJf archive.tar.xz dir/` for the best compression ratio of the common formats, at the cost of slower compression time. |
| `7z` | Create/extract 7-Zip archives. | Use `7z a -mx=9 archive.7z dir/` for maximum compression when archive size matters more than speed. |
| `hdiutil` **[M]** | Create, mount, and manage macOS disk images. | Use `hdiutil create -size 1g -fs APFS -volname "MyVol" image.dmg` to script disk-image creation for macOS installers/distributables. |

---

## 10. Package Management

| Command | Description | Best Practice / Example |
|---|---|---|
| `apt` / `apt-get` **[L]** | Install/update/remove packages on Debian/Ubuntu. | Always run `sudo apt update` before `sudo apt install pkg` — installing against a stale package index is a common source of failed installs. |
| `dpkg` **[L]** | Low-level tool to install/inspect `.deb` package files. | Use `dpkg -L package` to list every file a package installed, useful for tracking down where a binary or config file came from. |
| `yum` **[L]** | Package manager for older Red Hat/CentOS systems. | Use `yum history` to review recent transactions and `yum history undo <id>` to safely roll one back. |
| `dnf` **[L]** | Modern package manager for Fedora/RHEL systems. | Use `dnf history undo last` immediately if a `dnf upgrade` breaks something — DNF's transaction rollback is far friendlier than yum's. |
| `pacman` **[L]** | Package manager for Arch Linux and derivatives. | Use `pacman -Syu` (never split `-Sy` alone) to keep the system fully synced — partial upgrades are a classic cause of Arch breakage. |
| `snap` **[L]** | Install/manage universal Linux "snap" packages. | Use `snap list --all` to spot old revisions piling up, then `snap remove` unused ones to reclaim disk space. |
| `brew` **[M]** | Homebrew — the de facto package manager for macOS. | Run `brew doctor` after any weird install failure — it's the first diagnostic step Homebrew's own docs recommend. |
| `port` **[M]** | MacPorts package manager, an alternative to Homebrew. | Avoid mixing MacPorts and Homebrew installs of the same library — pick one package manager per machine to prevent PATH/linking conflicts. |
| `pip` / `pip3` | Install/manage Python packages. | Always `pip install` inside an activated virtual environment (`venv`), never into the system Python, to avoid dependency conflicts. |
| `npm` | Install/manage Node.js packages. | Use `npm ci` (not `npm install`) in CI/build pipelines — it installs exactly what's in `package-lock.json` for fully reproducible builds. |
| `gem` | Install/manage Ruby packages. | Use `bundle install` with a `Gemfile` for project dependencies rather than global `gem install`, to keep versions project-scoped. |

---

## 11. User & Group Management

| Command | Description | Best Practice / Example |
|---|---|---|
| `useradd` / `adduser` **[L]** | Create a new user account. | Use the friendlier `adduser username` (interactive, Debian/Ubuntu) over raw `useradd` when you also want a home directory and prompts set up automatically. |
| `userdel` **[L]** | Delete a user account. | Use `userdel -r username` to also remove the user's home directory and mail spool, avoiding orphaned data. |
| `usermod` **[L]** | Modify an existing user account's settings. | Use `usermod -aG groupname username` — always include `-a` (append); omitting it replaces *all* of the user's existing group memberships. |
| `groupadd` **[L]** | Create a new user group. | Create a dedicated group per shared project (`groupadd project-team`) rather than reusing broad system groups, to scope permissions tightly. |
| `groups` | Show the groups a user belongs to. | Run `groups username` after a `usermod -aG` change to confirm the membership actually took effect (may require re-login to apply). |
| `dscl` **[M]** | Directory Service command-line utility for managing users/groups. | Use `dscl . -list /Users` to enumerate all local macOS accounts, including hidden system ones `System Preferences` doesn't show. |
| `sysadminctl` **[M]** | Manage macOS user accounts and admin/secure-token settings. | Use `sysadminctl -secureTokenStatus username` to check FileVault secure-token status before troubleshooting a disk-encryption/login issue. |
| `last` | Show a listing of last logged-in users. | Run `last -20` to review recent login history when investigating unexpected/unauthorized access to a machine. |

---

## 12. Shell, Scripting & Environment

| Command | Description | Best Practice / Example |
|---|---|---|
| `bash` | Invoke or script with the Bourne Again Shell. | Start every bash script with `#!/usr/bin/env bash` and `set -euo pipefail` to fail fast on errors instead of silently continuing. |
| `zsh` | Invoke or script with the Z Shell. | Use zsh's built-in globbing (`**/*.js`) for recursive file matching without needing `find` for simple cases. |
| `sh` | Invoke the POSIX-compliant shell. | Write portable scripts targeting plain `sh` (not bashisms) when the script must run on minimal systems like Alpine or Debian's `dash`. |
| `export` | Set an environment variable and export it to child processes. | Put `export PATH="$HOME/bin:$PATH"` in your shell profile — prepend, don't overwrite, so system binaries stay reachable. |
| `alias` | Create a shortcut name for a command or command sequence. | Define `alias ll='ls -lah'` in your shell rc file for the listing command you'll type hundreds of times a day. |
| `unalias` | Remove a previously defined alias. | Use `unalias -a` to clear all aliases temporarily when debugging whether an alias is masking a real command's behavior. |
| `source` / `.` | Execute a script's commands in the current shell session. | Run `source ~/.bashrc` after editing your shell config to apply changes immediately, without opening a new terminal. |
| `history` | Show previously executed shell commands. | Use `history \| grep keyword` to relocate a complex command you ran earlier instead of retyping it from scratch. |
| `chsh` | Change a user's default login shell. | Use `chsh -s $(which zsh)` to switch your default shell cleanly via its full resolved path. |
| `set` | Set/display shell options and positional parameters. | Add `set -x` temporarily at the top of a script to trace every command as it executes — the fastest way to debug shell script logic. |
| `type` | Describe how a command name would be interpreted. | Run `type command` before debugging "wrong version being used" issues — it reveals if you're hitting an alias, function, or a different binary than expected. |
| `man` | Display the manual page for a command. | Use `man -k keyword` (equivalent to `apropos`) to search man page descriptions when you don't know the exact command name. |
| `help` | Display help for shell builtin commands. | Use `help cd` for builtins like `cd` or `export` — `man` won't cover them since they aren't separate executables. |
| `crontab` | Schedule recurring commands/scripts via cron. | Always redirect output in cron entries (`* * * * * cmd >> /var/log/cmd.log 2>&1`) — cron failures are otherwise silent and invisible. |
| `at` | Schedule a one-time command to run at a specified time. | Use `echo "command" \| at now + 1 hour` for one-off scheduled tasks instead of writing and removing a temporary cron entry. |
| `read` | Read a line of input from stdin into a shell variable. | Use `read -r -p "Continue? [y/N] " ans` — always pass `-r` to prevent backslash sequences from being mangled during input. |
| `test` / `[` | Evaluate conditional expressions in shell scripts. | Prefer `[[ -f "$file" ]]` (bash's extended test) over `[ -f "$file" ]` — it handles unquoted variables and pattern matching more safely. |

---

## 13. Disk, Volume & Filesystem

| Command | Description | Best Practice / Example |
|---|---|---|
| `mount` | Attach a filesystem to the directory tree. | Use `mount -o ro,noexec device /mnt/point` when mounting untrusted external media, to limit what can happen on it. |
| `umount` / `diskutil unmount` | Detach a mounted filesystem. | Always `umount /mnt/point` (or eject in Finder/`diskutil eject`) before physically removing external media, to avoid filesystem corruption. |
| `fdisk` **[L]** | Partition a disk. | Double- and triple-check the target device (`/dev/sdX`) with `lsblk` before running `fdisk` — the wrong device can silently destroy data on the wrong disk. |
| `mkfs` **[L]** | Create (format) a filesystem on a partition/device. | Confirm the exact partition (not the whole disk device) before running `mkfs.ext4 /dev/sdX1` — formatting the raw disk instead of a partition wipes the partition table too. |
| `fsck` | Check and repair a filesystem for errors. | Never run `fsck` on a mounted filesystem — unmount it first, or run it from a recovery/live environment for the root filesystem. |
| `diskutil` **[M]** | Manage disks, partitions, and volumes on macOS. | Use `diskutil list` to identify the correct disk identifier (e.g., `disk2`) before any partition/erase operation. |
| `lsblk` **[L]** | List information about all available block devices. | Run `lsblk -f` to see filesystem types and UUIDs at a glance before deciding which device to mount or format. |
| `blkid` **[L]** | Display block device attributes. | Use `blkid` to get a partition's UUID for a stable `/etc/fstab` entry, instead of relying on a device name like `/dev/sda1` that can shift across reboots. |

---

## 14. Miscellaneous Utilities

| Command | Description | Best Practice / Example |
|---|---|---|
| `clear` | Clear the terminal screen. | Use the `Ctrl+L` keyboard shortcut instead of typing `clear` — same effect, no need to leave the keyboard's home row. |
| `exit` | Exit the current shell session. | Use `exit 1` (non-zero) at the end of a script's error path so calling scripts/CI pipelines correctly detect failure. |
| `sleep` | Pause execution for a specified number of seconds. | Use `sleep 5` inside retry loops (`until cmd; do sleep 5; done`) to avoid hammering a not-yet-ready service. |
| `yes` | Repeatedly output a string until interrupted. | Use `yes \| command` to auto-confirm every prompt in a non-interactive script that otherwise expects manual "y" input. |
| `seq` | Print a sequence of numbers. | Use `for i in $(seq 1 10); do ...; done`, or prefer bash's native `{1..10}` brace expansion when portability to `seq` isn't a concern. |
| `bc` | Command-line calculator for arbitrary precision arithmetic. | Use `echo "scale=2; 10/3" \| bc` for floating-point math the shell's own `$(( ))` arithmetic can't do natively. |
| `pbcopy` / `pbpaste` **[M]** | Copy/paste text to and from the macOS clipboard. | Use `cat file \| pbcopy` to load a file's contents onto the clipboard directly from the terminal, skipping manual select-and-copy. |
| `xclip` / `xsel` **[L]** | Copy/paste text to and from the Linux clipboard. | Use `cat file \| xclip -selection clipboard` — the `-selection clipboard` flag targets the standard Ctrl+V clipboard, not X11's separate primary selection. |
| `say` **[M]** | Convert text to speech and speak it aloud. | Use `say "task complete"` at the end of a long-running build/script as an audible notification you don't have to babysit the terminal for. |
| `caffeinate` **[M]** | Prevent macOS from sleeping while a command runs. | Wrap a long download/build with `caffeinate -i long_command` to keep the Mac awake only for that command's duration. |
| `pmset` **[M]** | View or configure macOS power management settings. | Use `pmset -g` to check current power settings before adjusting sleep/display timers via this tool instead of digging through System Settings. |
| `defaults` **[M]** | Read/write macOS application and system preference (plist) settings. | Always back up a plist (`defaults read domain > backup.plist`) before scripting a `defaults write`, so a bad value is easy to revert. |
| `plutil` **[M]** | Validate and convert macOS property list files. | Use `plutil -lint file.plist` to catch a malformed plist before it causes a cryptic app-launch failure. |
| `shutdown` | Shut down or restart the system. | Use `sudo shutdown -h +10 "Maintenance in 10 min"` to warn logged-in users before a scheduled shutdown, rather than cutting sessions instantly. |
| `reboot` | Restart the system immediately. | Prefer `shutdown -r now` over bare `reboot` on shared servers — it goes through the same graceful service-stop sequence. |
| `git` | Distributed version control system for tracking code changes. | Write commit messages in the imperative mood ("Fix bug" not "Fixed bug") and commit small, logical, reviewable chunks rather than one giant diff. |

---

## Notes

- **GNU vs BSD differences**: macOS ships BSD-based core utilities (from Darwin/FreeBSD lineage), while most Linux distros ship GNU coreutils. Flags for commands like `sed`, `find`, `date`, and `ls` can differ subtly between the two (e.g., `sed -i` requires a backup-suffix argument on macOS but not on Linux GNU sed).
- Many "Linux-only" or "macOS-only" tools can be installed on the other platform (e.g., `brew install gnu-sed`, or `apt install lsof` is already standard on Linux while less common by default on minimal macOS installs).
- **General best practice**: when in doubt about a flag or behavior, always check `man command` or `command --help` on the actual machine you're working on — man pages reflect the exact installed version, which can differ from generic online references.
- This list covers the most commonly used commands; each OS has many more specialized and third-party CLI tools available.
