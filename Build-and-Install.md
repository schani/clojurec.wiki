## GNU/Linux

As the README.md states, you need to have a couple of prerequisites in place so that the following commands

~~~
pkg-config --cflags glib-2.0
pkg-config --cflags bdw-gc
~~~

will run without error.

### Debian-based

On Xubuntu 12.04, to get the above `pkg-config` commands to work, I needed to install: `libglib2.0-dev libgc-dev`.
