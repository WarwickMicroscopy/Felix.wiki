You can download Felix from GitHub directly.
***
Alternatively, you can also use pre-build RPM for Linux distributions. Point your Yast or zypper to

http://anorien.csc.warwick.ac.uk/mirrors/OBS/warwick.ac.uk:/Physics:/Felix/

and select the appropriate target architecture for your system. For example, for SuSe 13.1, type

> zypper addrepo http://anorien.csc.warwick.ac.uk/mirrors/OBS/warwick.ac.uk:/Physics:/Felix/openSUSE_13.1 felix

This gives

>Adding repository 'Felix'
>.............................................................................................................>.................[done]
>Repository 'Felix' successfully added
>Enabled: Yes
>Autorefresh: No
>GPG check: Yes
>URI: http://anorien.csc.warwick.ac.uk/mirrors/OBS/warwick.ac.uk:/Physics:/Felix/openSUSE_13.1

Then, install it via

>zypper install felix
