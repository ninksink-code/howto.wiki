# CONSOLE MODE
If you have issues of your machine seeming to totally lockup, the causes can generally be nailed down to a few depending on the system.
* DESKTOP
   * `<ctrl-F3>` will get you a full screen console, no-gui.  Then you can diagnose `dmesg` or other logs in `/var/log`
      * `<ctrl-F1>` will get you back into the GUI
   * Remotely login using ssh, IF you have `sshd` running.  To have `sshd` running you do the following:
```
sudo apt install openssh openssh-server # both client and server
```
   * You cannot (typically), by default in ssh configs, login remotely as root.  But you can login as an admin.
* SERVER
   * Every login via ssh will be a "console".  Servers typically never have a GUI interface or window manager running.
   
## Causes of Lockups
* Make sure your peripherals are plugged in properly
   * Even unplug them (usually they are USB) and replug them in.  If USB, try different ports.
* If You suspect Video/GPU, when it locks look for weirdly drawn anomalies on the screen.  Not a lot of help but it narrows your lockup to video/gpu.
* Video Card is bad or not seated properly.
* Video drivers are incorrect or are buggy.
   * You can choose to run the SW drivers versus drivers that take advantage of the GPU until you can discern the issue at hand.
      * You can do this through the GUI using the **Additional Drivers** interface (or command line)
         * GUI way
            * open “Software and Updates“. You can also directly open “Additional Drivers”
            * choose between *nouveau*(SW drivers) and whatever NVidia.  Typically the proprietary or generic will work the best.
      * To do this in the Console, you basically do
         * `sudo apt install <driver package>`: So you can switch between `nouveau` or `nvidia`.  The **install** removes replaces the drivers from your previous choice.
   * **AFTER** changing drivers, use `sudo reboot` IN THE CONSOLE to restart the machine so the new drivers take hold.
* Bad memory chips, try reseating them physically.  Usually the symptoms will vary and not be as consistent as when your video drivers cause your system to wonk.
* Bad storage:  Again, when main storage is wonky, the symptoms will typically vary
* STORAGE IS **FULL**.  This can wreak havoc and make systems seem to be locked up when they are not, they are just slow as hell, seemingly unresponsive.  How to know?
   * `df -vh`: look for entries that are 100% full.  CD ROMs will always be 100% full.  
      * How to figure out what drive `/dev/???` matters, especially in dual boot systems.  `df -vH .` ... the dot will force the examination of where you in your console/terminal on the OS drive mounts.  `tmpfs` mount points you can typically ignore.  Most drives are `/dev/sd???`.
   * what can fill storage?
      * Log files, especially ones for service resources like webservers (apache2 typically), DB (mysql or postgresql) logs that have been configured too loosely as to logging [typically configs are tweaked for diagnosing DB issues and forgotten about after the fire-fight is over], DB files usually due to heavy transaction DBs or DBs that are being filled by bad custom code.  Images and Videos can eat up tons of space, especially videos... LLDbs or LL Data stores.

      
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

# NETWORKING TOOLS
* sudo apt install net-tools
   * "ifconfig", "nslookup", "whois (ex: whois google.com see example below)"
* "sudo apt install nmap"
   * nmap is a nifty bad ass tool, that if a site has open ports you will know what they are (if they allow discovery).
   * Example `whois`
```
whois google.com
   Domain Name: GOOGLE.COM
   Registry Domain ID: 2138514_DOMAIN_COM-VRSN
   Registrar WHOIS Server: whois.markmonitor.com
   Registrar URL: http://www.markmonitor.com/
   Updated Date: 2019-09-09T15:39:04Z
   Creation Date: 1997-09-15T04:00:00Z
   Registry Expiry Date: 2028-09-14T04:00:00Z
   Registrar: MarkMonitor Inc.
   Registrar IANA ID: 292
```
   * Example `nmap`
```
nmap google.com
Starting Nmap 7.94SVN ( https://nmap.org/ ) at 2025-11-19 18:02 EST
Nmap scan report for google.com (142.250.217.174)
Host is up (0.044s latency).
Other addresses for google.com (not scanned): 2607:f8b0:4008:80b::200e
rDNS record for 142.250.217.174: mia07s60-in-f14.1e100.net
Not shown: 998 filtered tcp ports (no-response)
PORT    STATE SERVICE
80/tcp  open  http
443/tcp open  https
```
      * Comes in really handy for managing multiple servers
* `sudo apt install curl`
   * "curl" is a super powerful tool as well. You can even make manual CLI API calls using "curl"