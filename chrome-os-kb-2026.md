chrome-os-kb-2026
chrome-os-kb-2026.txt
[REDACTED NAME]
== HP Chromebook 14 ===
== Intel(R) Celeron(R) CPU N3450 @ 1.10GHz (4 threads, 2.200GHz) ==
[REDACTED NAME]
Date completed: 
== When it comes to Backups:
> If you have two, you have one. If you have one, you have none.
--- 
1-4-26
If I want to make this as plain as possible:
L on Linux and Crostini/Chromium
G on Google ChromeOS and Android
Everything else varies.
1-8-26
Adobe Express is... free, available on ChromeOS, and you can try it out as a guest (you just need to sign up to save your work)
https://new.express.adobe.com/new
1-14-26
Wed.
Google Gemini on ChromeOS is a web app (gemini.google.com).
It does not work offline.
1-20-26
Update schedule
This device will get automatic software and security updates until June 2027.
via [REDACTED NAME] IT asset disposition/E-recycling: ...the date your device(s) will stop receiving automatic ChromeOS updates, including security patches, bug fixes and new features.
...
Your Chromebook is up to date
Version 138.0.7204.301 (Official Build) (64-bit)
1-21-26
6:25 PM
Yesterday I bought a 32 GB and a 64 GB SD card. I started using the 64 GB for this laptop. I backed up debian-live-13.0.0-amd64-xfce.iso this morning.
2-3-26
Sorted apps and app folders by name accidentally.
2-5-26
Your Chromebook is up to date
Version 144.0.7559.108 (Official Build) (64-bit)
(Finally!)
...
Have app folders in new launcher:
    0 Don't Need
        Calculator
        Chrome Canvas
        Explore
        Google Chat
        Messages
        Play Book
        Slides
    AI
        Gemini
        NotebookLM
...
Note: it could be very convenient to have one Google account for Chromebook and Android, but there are problems. I get spam text messages on my phone and wouldn't want them popping up on my computer. An Android tablet with "Google 10" would be different. It's also very easy to accidentally click on ads and suspicious links on my phone and I wouldn't want to jeopardize my Chromebook if they had the same Google account.
2-13-26
New Chrome Kb shortcut found:
ctrl+1 - 8
(switch tabs 1 - 8)
And: ctrl+shift+D
Bookmark all tabs in current window and save to a new folder
2-17-26
Important acct.
Create a strong password
Your password must be 12 characters or longer. Don’t use common phrases or repeated characters, like abc or 111.
You’ve added your first authentication method! Add a second method as a backup.
Adding another authentication method prevents you from getting locked out of your account if you lose one of your methods.
2-18-26 3:49 PM (Wed.)
Your Chromebook is up to date
Version 144.0.7559.172 (Official Build) (64-bit)
2-19-26
Thu.
2/18/2026 17:27:47 I bought a 2GB USB drive for $5. It has a cap. It's for tech emergencies. Books due 3/11/2026.
2/19/2026 6:03:03 elementaryOS. DE: Pantheon. (See also Apple Liquid Glass). GNOME 2 to GNOME 3 (aka GNOME Shell) backlash. 
2/19/2026 6:04:37 https://www.google.com/search?q=using+dd+command+to+flash+an+iso
2/19/2026 6:05:00 sudo lsblk
2/19/2026 6:05:18 sudo umount /dev/sdX1
2/19/2026 6:05:52 sudo dd if=/path/to/linux.iso of=/dev/sdX bs=4M status=progress oflag=sync
2/19/2026 6:06:03 sudo eject /dev/sdX
...
The latest elementary OS 8.1 ISO file is approximately 3.3 GB in size.
...
cd /path/to/the/downloads
sha256sum -c --ignore-missing release.sha256.txt
(from bunsenlabs doc)