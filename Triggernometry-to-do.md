# Known issues

* PNG images with an alpha channel don't display properly, and the masking color blends into the images. This is due to a limitation with GDI, and isn't easy to fix unless an overlay is added/used.. and that's a whole another can of worms. I'm hoping to fix this, but I don't have a schedule for this item.
* When importing a trigger with launch trigger actions, trigger references will appear invalid in the import window. They will resolve properly after import, though, so it's just a display issue.
* Very rarely when adding the plugin to ACT the first time, it will fail with an error dialog saying the configuration couldn't be loaded, and write an invalid configuration file. Still looking for the reason, but a workaround is to delete the configuration file and try adding again.

# New features to be implemented

P1 = highest priority, P5 = lowest priority

* P5: Explore new audio playback methods so selecting output devices would be possible
* P5: New log textbox doesn't support zoom operations, try to find a way to renable zoom
* P5: Indeterminate state for tree view checkboxes