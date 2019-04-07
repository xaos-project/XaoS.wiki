XaoS is portable and works on many different platforms. Since not all platforms
are exactly the same, there are some differences between the behavior of XaoS
on different platforms. Here is documentation about each specific port.

## Linux 

### X11

The standard xlib driver does not require any GUI toolkits. The GUI is rendered natively by XaoS itself.

X11 driver was written by Jan Hubicka and Thomas Marsh, 1997.

### GTK User Interface (Beta)

The GTK+ user interface is approaching beta quality.  We welcome beta 
testers to try out this version and let us know what issues you encounter. 
Please share your feedback with us.

We ask that beta testers be advanced users who are comfortable compiling
software from source and submitting useful bug reports including backtraces.
If you are not comfortable with this, then please wait for the final version
to be released.  We would also really appreciate it if any experienced GTK+ 
developers can review our code and make suggestions for improvement. 

Since the GTK+ UI is still beta, it will not be compiled by default. 
You must explicitly enable it using the following
configure switch:

	--with-gtk-driver=yes

In addition, we recommend you disable all other drivers when using the GTK
driver using the following configure switches:

	--with-x11-driver=no

### AA-lib

The AA driver is currently the most portable driver for XaoS. It
is based on AAlib--a high quality ASCII-art library developed by the
[AA-project](http://aa-project.sourceforge.net).

It is a fully featured XaoS driver for text mode displays. It supports 256
colors and the mouse where possible.

It also has some extended features available from the UI menu:

#### Attributes

AA-lib may use character attributes to improve image quality. By default it
uses normal, dim and bold characters where possible, but you can also
enable different attributes like reversed or bold font characters. You may
also enable usage of non ansii/reversed characters if your device supports
it.

#### Font

AA-lib uses a bitmap image of the font to prepare the approximation table
used for ASCII art rendering. This bitmap is expected to be same as the one
used by your device. AAlib performs detection where possible however some
devices (like UNIX text terminals or MDA) do not support this. AAlib has
few font images compiled in, so in this case you should try to use one of
them to achieve best results.

#### Inversion

Some devices use inverse video: use this to get correct results on such
devices.

#### Dithering mode

Dithering is an way to get more exact color in approximations, by combining
more characters; but this method can produce ugly looking noise on certain
images. Use this menu to disable or tune it.

#### Palette options

By default AA driver uses the XaoS palette to render images, but it quite
often looks ugly on text displays. Here you can choose a special text
palette instead. Note that with filters enabled, the results may be rather
ugly. This function is available from the **palette menu**.

#### Save text screen

The normal save function will generate a PNG image instead of nice
ASCII-art. To save ASCII art use this function instead. It supports many
text file formats like HTML, ANSI, more, etc... It will also ask you for
font and attributes(see above). It is available from the **file menu**.

The AA-lib driver also provides the full set of standard AA-lib's command line
options. You may use them to tune parameters like gamma correction, and so on.
See xaos -help or the AA-lib documentation for details.

The AA driver was written by Jan Hubicka, 1997.

## Windows

The Windows driver should work with all 32-bit and 64-bit versions through Windows 10.
This driver has a native Windows look and feel. 

XaoS has many command line options. Some features are not available from the GUI. 
Because Windows applications can't have normal output, most of the critical messages
are displayed in message boxes, but some longer messages are omitted. 
The most significant omission is the help about command line options. 

Use -size WIDTHxHEIGHT command line option to change the default window size.

Win32 driver was written by Jan Hubicka, Jan Olderdissen and Pavel Tzekov, 1999.

### DirectX windowed driver

The DirectX driver is an alternative to the windowed driver.  It has almost the same behaviour
as the default Win32 driver but may perform better.

DirectX driver was written by Jan Hubicka, Jan Olderdissen and Pavel Tzekov, 1999.

### DirectX fullscreen driver

This driver allows the Windows port of XaoS to run in full screen mode. The
driver supports 256, 65536 and 16777216 color modes (24bpp and 32bpp) in all
resolutions supported by DirectX. You can change graphics mode by pressing the
= key (or by using the UI/Resize menu). If the selected mode is not supported,
the driver will restore the previous setting.

Use the -mode WIDTHxHEIGHTxDEPTH (like -mode 640x480x16) command line option to
change graphics mode.

If you want to start XaoS in DirectX, use the -driver dX-fullscreen option.

DirectX driver was written by Jan Hubicka, Jan Olderdissen and Pavel Tzekov,
1999.

## Mac OS X

XaoS has full support for Mac OS X including native menus, dialogs, help,
Finder integration, drag and drop, and basic AppleScript support.

The Mac OS X port of XaoS strives to provide a Mac-like experience, while
retaining compatibility with other platforms. Some Mac-specific details are
outlined below.

### Keyboard Shortcuts

XaoS menu functions have been mapped to commonly used Mac keyboard shortcuts.
For example, Open is Cmd-O and Undo is Cmd-Z, just as you would expect.

However, XaoS also has its own long-standing tradition of cross-platform
keyboard shortcuts. These keyboard shortcuts are also displayed in the menus
inside parentheses. For example, the menu item "Autopilot (a)" means that you
can press a (with no modifier keys) to activate Autopilot. All of these
traditional XaoS shortcuts do not use modifier keys, so they do not conflict
with any standard Mac OS X shortcuts.

In some cases, the same function may be performed with both a traditional XaoS
shortcut and a Mac OS X-specific shortcut. You can choose whichever one is more
comfortable for you.

### Full Screen Mode

The Mac OS X port supports a full screen mode. To enter it, select **Mac OS X
Full Screen Driver** from the **UI -> Driver** submenu. Once you enter full
screen mode, the menu bar will automatically hide. To access the menu bar, move
your mouse to the top of the screen and the menu bar will slide into view. When
you move your mouse away, it will automatically disappear again. To return to
windowed mode, select **Mac OS X Windowed Driver** from the **UI -> Driver**
submenu.

### Videator Support

XaoS for Mac OS X can send a live video stream to Stone Design's [Videator](http://stone.com/Videator/), 
which can then do post-processing using Mac OS
X's core video technology. This combination creates mind-blowing visuals that
are great for VJing (live video performance art).

To turn on output to Videator, select **Videator Output** from the **UI** menu.
See these [instructions](http://stone.com/Videator/VJ.html) for more details on using Videator with XaoS.

The Mac OS X driver was written by J.B. Langston, 2006-2008.