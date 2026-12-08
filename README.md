# image zoom 0.1.2

#### Basic image zoom functionality as a user script for your web browser.

This is a [user script](https://en.wikipedia.org/wiki/Userscript) for your web browser, you need a user script manager (such as [Greasemonkey](https://www.greasespot.net/), [Violentmonkey](https://violentmonkey.github.io/) or [Tampermonkey](https://www.tampermonkey.net/)) to install and use it.

This script allows you to easily zoom images in and out on web pages using your mouse buttons and mouse wheel.

## Installation

Once you have installed a user script manager in your web browser, simply click [the link to the raw version of this script](https://raw.githubusercontent.com/roger21/image-zoom/master/image_zoom.user.js) to install it. Your user script manager will then ask you to confirm the installation.

### Important note for Linux users

On Linux, the context menu is triggered on mousedown (rather than on mouseup, as on Windows), which prevents the script from working properly.

With Firefox, you can change this behavior by setting the `about:config` option `ui.context_menus.after_mouseup` to `true` (see bug [1360278](https://bugzilla.mozilla.org/show_bug.cgi?id=1360278)).

With Chromium, however, this does not appear to be possible.

### Tested platforms

So far, the script has been successfully tested on:

* Firefox / Windows
* Chromium / Windows
* Firefox / Linux, with the `ui.context_menus.after_mouseup` option set to `true`

## Usage

This script currently offers two zoom modes:

* **Maximize size:** Press and hold the right mouse button over an image, then click the left mouse button to enlarge the image to fit the browser window. Repeat the same action to restore the image to its original size.

* **Incremental zoom:** Press and hold the right mouse button over an image, then scroll the mouse wheel up or down to zoom in or out. Press and hold the right mouse button over the image again, then click the left mouse button to restore the image to its original size.

The following image can be used to test the script:

![test image](https://avatars0.githubusercontent.com/u/892186?s=460&v=4)

## Tweaking the script

Four settings can be adjusted in the script (you can edit the script directly from your user script manager):

* **`zoom_factor`:** A floating-point number greater than `1` that sets the factor by which the image is zoomed in or out with each mouse wheel movement when using the incremental zoom mode. The default value is `1.25` (125%).

* **`zoom_direction`:** Determines which mouse wheel direction zooms in (rather than out) when using the incremental zoom mode. Set it to any other value (such as `"up"`) to reverse the default behavior. The default value is `"down"`.

* **`zoom_follows_cursor_x`** and **`zoom_follows_cursor_y`:** Boolean values (`true` or `false`) that determine whether the incremental zoom mode follows the mouse cursor along the X and Y axes, respectively. The default value is `true` for both.

**Note:** This `README` was heavily rewritten using AI.
