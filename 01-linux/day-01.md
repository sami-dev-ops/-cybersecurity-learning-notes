# Day 1 - Linux Terminal & User Identity

## Commands Learned
* `echo "text"` — Prints a string of text directly to the terminal screen.
* `whoami` — Displays the username of the currently logged-in user (e.g., `labex`).
* `id` — Shows detailed identity info: your User ID (`uid`), Group ID (`gid`), and all groups you belong to.
* `id -un` — Prints only the effective username (`-u` = user, `-n` = name instead of number), giving the exact same output as `whoami`.

## Cybersecurity Takeaway
* Checking `whoami` and `id` is one of the very first commands security analysts and penetration testers run when accessing a system to see if they are a normal user or `root` (admin).
