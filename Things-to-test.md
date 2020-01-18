## Conditions

* Preference - Empty, Configured
* Local Storage - Empty, Configured
* Header editing - Enabled, Disabled
* Message format - HTML, Plain text
* Toolbar button - Placed, Hidden

## Operations

* Install
* Uninstall
* Edit Options
* Add Toolbar button
* Remove Toolbar button
* Launch editor from menu item
* Launch editor from shortcut key
* Launch editor from toolbar button - As HTML
* Launch editor from toolbar button - As plain text

## Corner cases 

* Launch editor from menu item when the toolbar button is hidden (#5)
* Change profile while compose window is open (#45)
* Non-UTF8 name, address or subject (#44)
* Letters with cedilla in name, address or subject (#25)
* Comma in address or recipient name (#54)
* Colon in name, address or subject (v0.5.3)
* Fail to launch editor executable (#19)
* Empty eml file (#11)
* Change options while compose window is open
* Edit a HTML message as plaintext
* Right-to-left languages like Arabic