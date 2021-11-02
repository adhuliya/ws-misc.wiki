Linux Workspace
===================

* <https://github.com/adhuliya/ws-misc/wiki/Linux-Workspace>
* [Lubuntu Manual](https://manual.lubuntu.me/stable/index.html)
* [Xfce Docs](https://docs.xfce.org/)


Notes
-------------
* systemd
   * [systemd](https://wiki.archlinux.org/title/systemd)
   * `man systemd`, `man systemctl`, ...
* tmux
   * [Getting Started](https://linuxize.com/post/getting-started-with-tmux/)
   * [tmux guide](https://tmuxguide.readthedocs.io/en/latest/tmux/tmux.html)
   * [tmux essentials](https://www.youtube.com/watch?v=Yl7NFenTgIo)
   * <https://www.sitepoint.com/10-killer-tmux-tips/>

Hibernation in Linux / LXQT
-----------------------------------
Hibernation using LXQT power manager worked after following the steps in [this blog](https://fitzcarraldoblog.wordpress.com/2018/07/14/configuring-lubuntu-18-04-to-enable-hibernation-using-a-swap-file/).

Also, [this resource](https://askubuntu.com/a/1114240/777713) is useful to associate hibernate action to the power button.

Later, I switched to Xfce window manager and the steps already done above worked well with it too.


Xfce Screensaver/LockScreen Issue
----------------------------
Xfce' screensaver invokes a lock screen which doesn't allow a login. So I had to remove it
and install `sudo apt-get install i3` and use the `i3lock` program and remove the xfce
screensaver with `sudo apt-get remove xfce4-screensaver`. Removing the screensaver was
necessary. I changed `Settings Editor > xfce4-session > LockCommand` to `i3lock -c 11511`.


Starting Ubuntu in terminal mode
--------------------------------------
Now I have started opening ubuntu in terminal mode and then start `startxfce4`
if needed and keep putting the system to hibernate to save current work and boot time.
I needed to change the `/etc/default/grub` and set the default boot target to `multi-user.target`
using `systemctl`.
(Ref: https://askubuntu.com/a/859637)


Other Resources
----------------------------
* [Linux and the Intel's S0IX States](https://01.org/blogs/qwang59/2018/how-achieve-s0ix-states-linux)

