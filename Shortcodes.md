There are some new shortcodes introduced that will help you out for pulling in content from the current Event. These are especially useful in global content blocks, so that you can re-use the block on multiple events and still show event-specific information. None of these shortcodes have any settings available, and should be edited with a single code like this: `[event_title]`

* `[event_title]`
* `[venue_address]`
* `[venue_map]`

There is also a `[button]` shortcode which can either link to another page, or show a custom event widget. The following attributes are available:

* `link`: a URL to link to. 
* `modal`: an event widget ID.
* `size`: can be the following - `small`, `medium`, `large`
* `style`: can be the following - `secondary`
* `new_tab`: can be set to `true`
