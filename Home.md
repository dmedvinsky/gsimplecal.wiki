Welcome to the gsimplecal wiki!

# Installation

### Packages

There are several maintained packages that I know of:

* [Arch Linux](http://www.archlinux.org/packages/community/x86_64/gsimplecal/)
* [Debian Linux](http://packages.debian.org/wheezy/gsimplecal)
* [Ubuntu Linux](http://packages.ubuntu.com/quantal/gsimplecal)

You can install them as usual:

    # Arch
    sudo pacman -Sy gsimplecal
    # Debian, Ubuntu
    sudo apt-get install gsimplecal


### Building manually

Choose one of two options to get the sources:

1. clone the repository

        git clone git://github.com/dmedvinsky/gsimplecal.git
        cd gsimplecal

2. download the tarball ([[list of downloads|https://github.com/dmedvinsky/gsimplecal/downloads]])

        wget $url
        tar zxvf gsimplecal*.tar.gz
        cd gsimplecal*

Now build it

    ./autogen.sh
    ./configure
    make

And install it

    sudo make install


# Dependencies

### Buildtime:

* autotools (autogen, autoconf, automake)
* pkg-config
* libgtk2-dev
* c++ compiler (tested only with g++)

### Runtime:

* libc
* libstdc++
* libglib
* libgtk2

# Configuration and usage

See the [`man gsimplecal`](https://github.com/dmedvinsky/gsimplecal/blob/master/doc/gsimplecal.1) for configuration details.

## Useful tips

As of version 0.6 *gsimplecal* now can handle two command line arguments: `next_month` and `prev_month`. When you run *gsimplecal* first time it ignores those arguments, but when you run it again while calendar is shown, it makes the running instance switch the months, forwards and backwards accordingly.

So here is now you can use this feature, for example with *openbox* and *tint2*:

In `~/.config/tint2/tint2rc`:

    clock_lclick_command = gsimplecal prev_month
    clock_rclick_command = gsimplecal next_month

In `~/.config/openbox/rc.xml`:

    <applications>
        <!-- ... -->
        <application class="Gsimplecal">
            <focus>yes</focus>
            <position force="yes">
                <x>-0</x>
                <y>0</y>
            </position>
            <decor>no</decor>
            <shade>no</shade>
            <layer>above</layer>
            <iconic>no</iconic>
            <skip_pager>yes</skip_pager>
            <skip_taskbar>yes</skip_taskbar>
            <fullscreen>no</fullscreen>
            <maximized>no</maximized>
        </application>
        <!-- ... -->
    </applications>

In this way you can click the clock with left or right mouse button to pop up the *gsimplecal*, then click the right button to go to the next month, left button — previous month. Even though you can use the arrow buttons to switch months, in this way you don't need to move your mouse. That's great! :-)

“How can I close the *gsimplecal* in this way?” you may ask me. Here's the answer: first of all you can use your window manager's key sequence to close the window. But since version 0.5 *gsimplecal* supports keyboard shortcuts, so you can simply hit Escape (or Ctrl+Q, or Ctrl+W) to close it.