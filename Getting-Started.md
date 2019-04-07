## What is XaoS?

XaoS is a realtime interactive fractal zoomer. This means that it lets you
zoom smoothly into any place in the fractal you choose without the long 
calculation required by most other fractal generators. It now has many
other features too, like different fractal types, autopilot, special coloring
modes, support for various bit depths (8bpp, truecolor, hicolor and realcolor),
random palette generation, color cycling, etc.

## Basic Controls

You can use the mouse to zoom in and out. The pan function allows you to drag and drop the image in any direction to change the center without zooming in or out. The button you press determines the action performed:

Action | Mouse Button | Mac Equivalent
-- | -- | --
Zoom in | `Left` | `Click`
Zoom out | `Right` | `Ctrl+Click`
Pan | `Center` or `Left+Right` | `Shift+Click`

On Macs with a single button mouse, use the Mac equivalents to simulate the other buttons.  XaoS offers two additional ways to pan on a Mac:

* On a Mac laptop, `swipe two fingers` across your trackpad to pan in any direction.  
* If you have a Mighty Mouse, you can pan the image using your scroll ball.

**Note**: The behavior of the mouse buttons can change when special modes are enabled. 
If you enable rotation, the first button is used to rotate the image. Also, 
in fast Julia mode, the first button is used to change the seed.

Many commonly-used functions in XaoS are accessible using keyboard shortcuts. 
These shortcuts do not use any modifier keys such as CTRL or ALT.

key | function
-- | --
`Up` / `Down` | increase/decrease zoom speed
`Left` / `Right` | increase/decrease iterations
`q` | quit
`u` | undo last change
`f` | incoloring mode
`c` | outcoloring mode
`e` | filter
`i` | plane
`d` | default palette
`p` | random palette
`+` / `-` | shift color palette
`y` | color cycling
`Y` | reverse color cycling
`Left` / `Right` | change cycling speed (while in color cycling mode)
`m` | Mandelbrot mode
`b` | perturbation
`k` | periodicity checking
`j` | fast Julia mode
`o` | rotation
`a` | autopilot
`v` | VJ mode
`r` | recalculate
`z` | interrupt
`/` | status
`l` | mini-status
`!` | command
`h` | help

All other functions are available from the menu, which (in the default
configuration) are displayed when you move the mouse to the top of the
screen/window. As a reminder, shortcut keys are displayed next to the menu
items they trigger.

## Animated Tutorials

XaoS has many built-in animated tutorials that will teach you about Fractals
and demonstrate all of it's features. These tutorials are accessible through
the help menu.  For each tutorial, you can watch the whole story, or skip to
the part you're interested.

## Fractal Calculations

In order to get the most out of XaoS, you need to understand a few things about how
fractals are calculated.

## Fractal Formulas

Different mathematical formulas yield very different fractals.  XaoS supports many
formulae other than the Mandelbrot set. These formulas can be selected from the 
`Fractal->Formula` menus. You may also change formula using number keys `0`-`9`
or `SHIFT`+*letters*. 

key | formula
-- | --
1 | Mandelbrot
2-5 | Higher-powered Mandelbrot sets
6 | Newton
7 | Fourth ordered Newton
8 | Barnsley
9 | Barnsley's second fractal
0 | Barnsley's third fractal
SHIFT-A | Octo
SHIFT-B | Phoenix
SHIFT-C | Magnet
SHIFT-D | Magnet2
SHIFT-E | Triceratops
SHIFT-F | Catseye
SHIFT-G | Mandelbar
SHIFT-H | Lambda
SHIFT-I | Manowar
SHIFT-J | Spider
SHIFT-K | Sierpinski Gasket
SHIFT-L | Sierpinski Carpet
SHIFT-M | Koch Snowflake

### Mandelbrot/Julia switching

Most of the fractals displayed by XaoS (currently all of them) have two forms:
Mandelbrot and Julia. Every point in a Mandelbrot set has its own Julia set. To
see more about this correspondence, try the tutorial on Julia sets from the 
Introduction to fractals.

In the Mandelbrot mode, you can get a corresponding Julia by moving the mouse
to an interesting point and pressing `m`. To get back press `m` again. Some
fractals (Barnsley and phoenix) are already in their Julia versions, because
the Mandelbrot ones are boring. But by pressing `m` in such fractal you should
get the Mandelbrot version, and by choosing another point as the base point and
pressing M again you should get a completely different fractal. The most
interesting points for Julia sets are at the boundaries of the Mandelbrot set.
Most of the Julias inside or outside the set are boring.

### Fast Julia preview mode

Fast Julia mode is a quick way to find a point to use as a base for the Julia
set.. Just press `j` and a small Julia set will be displayed in the top left
corner. Then move the mouse around with button 1 depressed, and the Julia for
the point the mouse is over will be automatically generated.

### Iterations

Fractals are calculated by looping over a formula repeatedly.  The behavior of the
formula after a certain number of iterations determines the colors of the fractal.
As you dive deeper into the fractal, the number of iterations required increases.
In order to complete the calculations in a reasonable amount of time, XaoS uses an 
iteration limit.  If you start to see areas of low detail on the interior of a fractal,
you probably need to increase the iteration limit.  Be aware that selecting a higher
iteration limit will slow down the calculation of the fractal.  The iteration limit
can be entered directly from the menu or decreased and increased
using the arrow keys `Left` and `Right`, respectively.

### Precision Limits

Computers calculate floating point numbers with a limited precision. Usually on
Intel processors, XaoS uses 80-bit precision.  After a few minutes of zooming in, the
fractal will stop zooming and become blocky as the precision of your CPU reaches
its limit. If you reach this point, there is no way around it except to zoom back out
and choose a different area. Don't worry, there are still plenty of interesting areas
to explore since you will already have zoomed in approximately 64 051 194 700 380 384 times.
Algorithms with unlimited precision exist, but they are too slow for real-time zooming.

### Zooming Speed

You can increase or decrease the zooming speed using the `Up` and `Down` arrow
keys.  Zooming faster means your computer has less time to calculate the fractal, so 
the image may get blocky if your CPU can't keep up.  If this happens, stop zooming
for a while, and the details will fill in again.  Zooming out is generally slower

### Out-coloring modes

To make fractals more interesting, different coloring modes for points outside
the set are provided. "Classical coloring mode" uses the number of iterations
that the orbit required to escape to (nearly) infinity. You can change this
mode from the `Fractal menu` or by pressing `c` To see more about coloring
modes, try the tutorial on :tutor:`Incoloring modes <incolor.xaf>` from
the XaoS features overview.

Those cryptic names for coloring modes are mathematical formulae, where
**iter** means number of iterations, **real** means real coordinate of last
orbit, and **imag** means imaginary coordinate of last orbit.

### In-coloring mode

In-coloring mode is similar to out-coloring, except that it changes how things
inside the set are displayed. This can also be changed from the `Fractal`
menu or by pressing `f`.

You might also want to see the tutorial on :tutor:`Out-coloring modes <outcolor.xaf>` from the XaoS features overview.

### Planes

All fractals displayed by XaoS are functions with a complex parameter. It can
be displayed in the normal complex plane, where x is the real part of the
number, and y is the imaginary part; but it can also be displayed in a number
of other planes. You can select the plane to use from the `Fractal` menu, or
by pressing `i`.

Like the coloring modes, planes have cryptic names. You guessed it, they're
mathematical formulae. Here mu means coordinates in the normal complex plane.
If you have coordinates in 1/mu plane, and you need coordinates in the a
complex plane (to calculate the Mandelbrot set) you simply use the coordinates
as mu. Lambda is another plane that can be converted to mu using a similar
formula.

plane | description
-- | --
mu | normal mode.
1/mu | Inversion: infinity goes to 0 and 0 goes to infinity.
1/(mu+0.25) | Similar to inversion, but moves the center outside of the Mandelbrot set so    that it looks parabolic.
lambda | Lambda plane.
1/lambda | Inversion of lambda plane.
1/lambda-1 | Inversion with moved center.
1/(mu-1.40115) | A very interesting mode for the Mandelbrot set. It makes small things big, so you can browse the set's details easily.

### Palette

If you think that the default XaoS colors are ugly or you are just bored by
them you can change it by pressing `p`. XaoS will automatically generate random
palettes. Some of them look ugly, so press `p` again to get another one until you
find one you like.

### Palette cycling

This is a very old trick that makes the Mandelbrot set a little flashier. You
may enable or disable it using Y. In the truecolor modes you need to enable the
:ref:`palette emulator filter <palettef>` first. This is done via the E key, or
from the filter menu.

### Filters

Many interesting effects are done by post-calculation filters.
XaoS has filters that do everything from embossing, through motion-blurring,
right through to turning the fractal into a stereogram. To enable them use the
filter menu or press `e`.

### Autopilot

XaoS has a special autopilot that automatically drives into interesting 
boundaries of the set. So you can press `a`, play your favorite music, have a drink,
and relax. Many pictures in the XaoS gallery were discovered using the autopilot.

The autopilot also has some additional features. It turns back when the zoomed
picture stops being interesting, and is able to spot when it's zoomed into a
really boring part (or has reached the limit of floating point numbers) and
restart zooming from the top.

### Changing resolution

XaoS usually starts in a low resolution (640x480 or thereabouts) to make
calculations faster. If you have a fast computer or you need to save bigger
images, you may change the resolution. This can be done by pressing `=` in
the full screen drivers, or simply by resizing the XaoS window.

### Changing drivers

XaoS sometimes has more than one driver available. You may change it on the fly
in case you want a different one. For example, XaoS started in X11 can be
switched at runtime to use the AA driver. This can be done from the UI menu.

This action is bit dangerous, because XaoS can crash during initialization if
there is some problem with the driver; XaoS tries to initialize a new
driver, and if it fails it attempts to return back to the original. Sometimes
this is impossible, and all XaoS can do is terminate.