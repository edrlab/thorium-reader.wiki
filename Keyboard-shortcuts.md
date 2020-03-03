Note to developers: [this PR](https://github.com/readium/readium-desktop/pull/958) introduced support for configurable keyboard shortcuts in Thorium.

* `CTRL` + `F10`: in reader and library windows, moves the keyboard focus to the "main" area landmark (in the reader view, this is immediately before the frame that displays publication content)
* `CTRL` + `t`: in reader and library windows, moves the keyboard focus to the top horizontal toolbar, immediately before the "skip" link (which moves focus to the "main" area landmark)
* `CTRL` + `n`: in reader window, moves the keyboard focus to the navigation panel (table of contents, bookmarks, etc.)
* `CTRL` + `s`: in reader window, moves the keyboard focus to the settings panel (user preferences for displaying publication content)
* `CTRL` + `b`: in reader window, toggle bookmark (a notification is produced so that screen readers announce the change)
* `CTRL` + `F11`: in reader window, toggle fullscreen
* `CTRL` + `i`: in reader window, publication info popup modal dialog (may be used in future Thorium version for similar feature in library window)
* `CTRL` + `f`: in library window, moves the keyboard focus to the search input text of local bookshelf or OPDS feed (may be used in future Thorium version for similar feature in reader window)
* `CTRL` + `left` or `right`: in library window for OPDS feeds, activates the previous or next pagination links
* `CTRL` + `SHIFT` + `ALT` (except on MacOS) + `left` or `right`: in reader window, move to previous or next "chapter" (spine item in the reading order of the publication). Note that the keyboard focus is automatically moved to the "main" area landmark, which is immediately before the frame that displays publication content (just like when following / activating a link in the table of contents).
* `left` or `right`: in reader window, move to previous or next "page" (or scroll unit, if pagination is disabled)