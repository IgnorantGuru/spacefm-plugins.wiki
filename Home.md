##IgnorantGuru's SpaceFM Plugins

This page lists plugins *developed by [IgnorantGuru](http://igurublog.wordpress.com/)* for the [SpaceFM](http://ignorantguru.github.com/spacefm/) file manager.

To see ***ALL SpaceFM Plugins***, visit the [SpaceFM Plugins Wiki](https://github.com/IgnorantGuru/spacefm/wiki/plugins).

For installation instructions, see the [User's Manual](http://ignorantguru.github.com/spacefm/spacefm-manual-en.html#plugins-install).

For bugs, requests, or questions with the plugins below, please use [this issue tracker](https://github.com/IgnorantGuru/spacefm-plugins/issues).

To be notified of updates to the plugins below, [watch](https://help.github.com/articles/watching-repositories) the [repo](https://github.com/IgnorantGuru/spacefm-plugins) or [subscribe to feed](https://github.com/IgnorantGuru/spacefm-plugins/commits/master.atom).  See [recent changes](https://github.com/IgnorantGuru/spacefm-plugins/commits/master).

**USE AT YOUR OWN RISK!** It is your responsibility to evaluate the safety and applicability to your purposes of all plugins here. To preview the contents of a plugin, extract the tar.gz file and open each file it contains in a text editor. Or, install or copy the plugin in SpaceFM and use Design Mode to see the command or script the plugin uses before running it.  You can also browse the files at [IgnorantGuru's SpaceFM Plugins Repo](https://github.com/IgnorantGuru/spacefm-plugins/).

***Please contribute!***  All plugins here are libre/licensed freely.  You are encouraged to modify them, give them a new name, and [share your version](https://github.com/IgnorantGuru/spacefm/wiki/plugins).




<a id="ig-burn-tools"><a href="#ig-burn-tools">IG Burn Tools</a></a>
-------------------------
The IG Burn Tools plugin allows SpaceFM to be used as a simple GUI burning app.  While it can be used as-is, it also allows you to easily customize burn commands and add additional functionality.  You are also free to release modified versions of this plugin under a new name.  See [Screenshots](https://github.com/IgnorantGuru/spacefm-plugins/wiki/IG-Burn-Tools-Screenshots) & [README](https://github.com/IgnorantGuru/spacefm-plugins/blob/master/ig-burn-tools/src/cstm_697dd9ec/README) & [ChangeLog](https://github.com/IgnorantGuru/spacefm-plugins/blob/master/ig-burn-tools/src/cstm_697dd9ec/ChangeLog).  To be notified of updates, [watch](https://help.github.com/articles/watching-repositories) the [repo](https://github.com/IgnorantGuru/spacefm-plugins) or [subscribe to feed](https://github.com/IgnorantGuru/spacefm-plugins/commits/master.atom).

**Requirements:**
* [spacefm](http://ignorantguru.github.com/spacefm/) v0.8.3 or later
* [udevil](http://ignorantguru.github.com/udevil/)
* cdrecord OR cdrskin OR wodim         (OR customize your burn commands)
<br>NOTE:  Use of the [genuine cdrtools](http://cdrecord.berlios.de/private/linux-dist.html) or cdrskin is recommended over wodim (cdrkit). 
* mkisofs OR xorrisofs OR genisoimage  (OR customize your burn commands)
* eject

**Download:** [IG-Burn-Tools.spacefm-plugin.tar.gz](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-burn-tools/pkg/IG-Burn-Tools.spacefm-plugin.tar.gz) + [IG-Burn-Tools.spacefm-plugin.tar.gz.sig](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-burn-tools/pkg/IG-Burn-Tools.spacefm-plugin.tar.gz.sig)





<a id="ig-paste-into"><a href="#ig-paste-into">IG Paste Into</a></a>
-------------------------
Paste Into pastes clipboard files into a single selected folder, or else 
into the current folder.  It is intended to replace or supplement SpaceFM's 
built-in Paste command.

This plugin is designed to be added to the file list's right-click menu.  To 
add it there, right-click on a file and then right-click on any menu item 
such as Copy.  Select New|Import|URL from the design menu and enter [this link](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-paste-into/pkg/IG-Paste-Into.spacefm-plugin.tar.gz).


See [README](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-paste-into/src/cstm_07ce0964/README), [view the script](https://github.com/IgnorantGuru/spacefm-plugins/blob/master/ig-paste-into/src/cstm_07ce0964/exec.sh).  To be notified of updates, [watch](https://help.github.com/articles/watching-repositories) the [repo](https://github.com/IgnorantGuru/spacefm-plugins) or [subscribe to feed](https://github.com/IgnorantGuru/spacefm-plugins/commits/master.atom).

**Requirements:**
* [spacefm](http://ignorantguru.github.io/spacefm/) v0.8.7 or later

**Download:** [IG-Paste-Into.spacefm-plugin.tar.gz](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-paste-into/pkg/IG-Paste-Into.spacefm-plugin.tar.gz) + [sig](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-paste-into/pkg/IG-Paste-Into.spacefm-plugin.tar.gz.sig)





<a id="ig-spacetv"><a href="#ig-spacetv">IG SpaceTV</a></a>
-------------------------
The IG SpaceTV plugin is ideal for an HTPC setup or any media PC.

SpaceTV adds resumable video playback to SpaceFM via the [mpv video player](http://mpv.io). mpv is an actively developed and feature-rich fork of the mplayer/mplayer2 video players.

SpaceTV allows you to play videos in fullscreen without a video player window, resuming videos from their last position and restoring mpv volume and other settings.  It can also resume the last played video or prior videos.  mpv options may be set globally and on a per video basis.

To get the most out of this plugin, **be sure to read the INSTALLATION section** of [README](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-spacetv/src/cstm_325c1cf6/README).  It's best to read the whole file.  Also see the [release announcement](http://igurublog.wordpress.com/2014/01/19/introducing-spacetv-a-new-spacefm-plugin-for-home-theaters/) for an introduction.

The [spacetv.sh script](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-spacetv/src/cstm_325c1cf6/spacetv.sh) can also be used independently of SpaceFM for resumeable playback.  It requires only mpv.  Run <code>spacetv.sh --help</code>

To be notified of updates, [watch](https://help.github.com/articles/watching-repositories) the [repo](https://github.com/IgnorantGuru/spacefm-plugins) or [subscribe to feed](https://github.com/IgnorantGuru/spacefm-plugins/commits/master.atom).

**Requirements:**
* [spacefm](http://ignorantguru.github.io/spacefm/) v0.9.0 or later
* [mpv](http://mpv.io)
* mpv recommends ffmpeg (or libav)  [see wiki comparison article](https://github.com/mpv-player/mpv/wiki/FFmpeg-versus-Libav)

**Download:** [IG-SpaceTV.spacefm-plugin.tar.gz](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-spacetv/pkg/IG-SpaceTV.spacefm-plugin.tar.gz) + [sig](https://raw.github.com/IgnorantGuru/spacefm-plugins/master/ig-spacetv/pkg/IG-SpaceTV.spacefm-plugin.tar.gz.sig)





<a id="ig-example-application"><a href="#ig-example-application">IG Example Application</a></a>
-------------------------
Example Application doesn't do anything useful, but the script demonstrates one method of controlling SpaceFM Dialog from a script, effectively making a small application.  The widgets shown in the Example Application, and their functions, are arbitrary and unimportant, and may be replaced with whatever widgets your application requires.  The method of communication/control between the script's main loop and the running dialog is the primary purpose of this example.

In simpler examples, SpaceFM Dialog may be used to show a dialog, and interacting with the dialog may execute some simple commands, as shown in multiple examples in the [user's manual](http://ignorantguru.github.io/spacefm/spacefm-manual-en.html#dialog).  When the dialog is closed, the script may then perform a function based on what the user had entered in the dialog.

However, in an application, we want the dialog window to stay open and perform more extensive actions as the user interacts with it, not just when the dialog is closed.  This is more like writing an application in Python or C, where a window is shown, then a main loop is run which handles events in the window and runs code blocks to respond.  In Example Application, such a main loop is setup in bash, with events and dialog commands communicated via pipes.  [Read more...](https://raw.githubusercontent.com/IgnorantGuru/spacefm-plugins/master/ig-example-app/src/cstm_66ed13fb/README)

See [README](https://raw.githubusercontent.com/IgnorantGuru/spacefm-plugins/master/ig-example-app/src/cstm_66ed13fb/README), [view the script](https://github.com/IgnorantGuru/spacefm-plugins/blob/master/ig-example-app/src/cstm_66ed13fb/exec.sh).  To be notified of updates, [watch](https://help.github.com/articles/watching-repositories) the [repo](https://github.com/IgnorantGuru/spacefm-plugins) or [subscribe to feed](https://github.com/IgnorantGuru/spacefm-plugins/commits/master.atom).

**Requirements:**
* [spacefm](http://ignorantguru.github.io/spacefm/) v0.9.3 or later is recommended

**Download:** [Example-Application.spacefm-plugin.tar.gz](https://raw.githubusercontent.com/IgnorantGuru/spacefm-plugins/master/ig-example-app/pkg/Example-Application.spacefm-plugin.tar.gz) + [sig](https://raw.githubusercontent.com/IgnorantGuru/spacefm-plugins/master/ig-example-app/pkg/Example-Application.spacefm-plugin.tar.gz.sig)
