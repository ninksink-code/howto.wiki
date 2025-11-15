# DMESG
`dmesg` displays kernel related events.
* logs are in `/var/log/dmesg[.0-N]`
   * `.0-N` log files are rotated with the lower number `0` being the next most recent version of `/var/log/dmesg`.  1 is older, 2 is older than 1 etc.
*  Viewing dmesg logs
   * `sudo dmesg`
   * `sudo dmesg -wH` (watch dmesg in real time.  Example, inserting a USB device with trigger logging and you will see it)
      * NOTE: press enter for a blank line to appear so you can discern when the most recent events occurred.
   * `sudo dmesg | less -i` (pipe output of dmesg to a paging tool `less`, the `-i` lets your search efforts using `/` be case insensitive. 

# `/var/log`
Usually all logs are here or in subdirs (subdir example: `/var/log/apache2`)
## Watching logs
* `cat /path/to/log/file | less`
* `cat /path/to/log/file | vim -` (this comes in handy compared to less in that vim is a editor with more capabilities)
* `sudo multitail /path/to/log/file` (this is a really handy tool with all kinds of nifty features, like watching multiple logs at once, press ENTER to get a *red* line to separate the old lines from new lines as you trigger events that log)
   * `sudo apt install multitail` (this is never default tool in distros)
* `sudo tail -f /path/to/huge/giant/log/file/that/multitail/will/bomb/on` (or on small files if you don't have `multitail` at the ready)
   * With huge log files, I am talking about millions of lines `multitail` has issues.

# `top`
This is an excellent tool to monitor resources like memory and processes and such
## `htop`
A HP derivative of `top` with tons of nice visual and other features.
* Here are several very useful versions of `top`
   * [Other top type programs](https://www.jeffgeerling.com/blog/2025/top-10-ways-monitor-linux-console)