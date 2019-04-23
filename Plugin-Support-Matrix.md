Attempt to document support status for various plug-ins.

| Plugin | Works? | Issues/Notes |
|--------|-----------|--------|
|[Add `<head>` element](http://piwigo.org/ext/extension_view.php?eid=582)|Yes||
|[Additional Pages](http://piwigo.org/ext/extension_view.php?eid=153)|Yes||
|[Admin Tools](http://piwigo.org/ext/extension_view.php?eid=720)|Yes||
|[Advanced Menu Manager](http://piwigo.org/ext/extension_view.php?eid=250)|**No**|Would need a bootstrap port, see also [bootstrapdefault/issues/10](https://github.com/Philio/bootstrapdefault/issues/10)|
|[Batch Downloader](http://piwigo.org/ext/extension_view.php?eid=616)|Yes|requires [template/_plugin_fixes_js.tpl_](https://github.com/tkuther/piwigo-bootstrap-darkroom/blob/master/template/_plugin_fixes_js.tpl)|
|[Contact1menu](http://piwigo.org/ext/extension_view.php?eid=479)|Yes|requires [template/_plugin_fixes_js.tpl_](https://github.com/tkuther/piwigo-bootstrap-darkroom/blob/master/template/_plugin_fixes_js.tpl)|
|[Copyrights](http://piwigo.org/ext/extension_view.php?eid=537)|Yes||
|[Download by Size](http://piwigo.org/ext/extension_view.php?eid=703)|Yes|requires [template/_plugin_fixes_js.tpl_](https://github.com/tkuther/piwigo-bootstrap-darkroom/blob/master/template/_plugin_fixes_js.tpl)|
|[Embedded Videos](http://piwigo.org/ext/extension_view.php?eid=136)|Yes, partially|In PhotoSwipe, only the thumbnail is displayed, no video|
|[EXIF View](http://piwigo.org/ext/extension_view.php?eid=155)|Yes||
|[Extended Description](http://piwigo.org/ext/extension_view.php?eid=175)|Yes||
|[Facetag](http://piwigo.org/ext/extension_view.php?eid=845)|Partially|Menu button doesn't work|
|[gdThumb](http://piwigo.org/ext/extension_view.php?eid=771)|Yes||
|[GThumb+](http://piwigo.org/ext/extension_view.php?eid=591)|Yes||
|[Language Switch](http://piwigo.org/ext/extension_view.php?eid=123)|Yes|requires Language Switch version >= 2.8.6.1|
|[Manage Properties Photos](http://piwigo.org/ext/extension_view.php?eid=783)|**No**|expects a different DOM structure for preg_replace, no template support|
|[Mugshot](http://piwigo.org/ext/extension_view.php?eid=867&rid=6496)|Yes||
|[OpenStreetMap](http://piwigo.org/ext/extension_view.php?eid=701)|Yes|requires [template/_plugin_fixes_js.tpl_](https://github.com/tkuther/piwigo-bootstrap-darkroom/blob/master/template/_plugin_fixes_js.tpl)|
|[Perso Favicon](http://piwigo.org/ext/extension_view.php?eid=462)|Yes|Changes only the favicon, not the app icons|
|[Perso Footer](http://piwigo.org/ext/extension_view.php?eid=554)|Yes||
|[Piwecard](http://piwigo.org/ext/extension_view.php?eid=487)|Yes|The form uses its default styling, pretty much not looking like Bootstrap|
|[Protected Albums](http://piwigo.org/ext/extension_view.php?eid=597)|Yes|requires [template/_plugin_fixes_js.tpl_](https://github.com/tkuther/piwigo-bootstrap-darkroom/blob/master/template/_plugin_fixes_js.tpl)|
|[PWG Stuffs](http://piwigo.org/ext/extension_view.php?eid=190)|Yes||
|[Social Connect](http://piwigo.org/ext/extension_view.php?eid=684)|Partially|only the navbar integration is covered|
|[rightClick](http://piwigo.org/ext/extension_view.php?eid=401)|Yes||
|[RV Maps & Earth](http://piwigo.org/ext/extension_view.php?eid=122)|Yes|requires [template/_plugin_fixes_js.tpl_](https://github.com/tkuther/piwigo-bootstrap-darkroom/blob/master/template/_plugin_fixes_js.tpl)|
|[RV Menutree](http://piwigo.org/ext/extension_view.php?eid=238)|**No**|expects a different menu structure|
|[RV Thumb Scroller](http://piwigo.org/ext/extension_view.php?eid=493)|Yes||
|[User Collections](http://piwigo.org/ext/extension_view.php?eid=615)|Yes|requires [template/_plugin_fixes_js.tpl_](https://github.com/tkuther/piwigo-bootstrap-darkroom/blob/master/template/_plugin_fixes_js.tpl)|
|[VideoJS](http://piwigo.org/ext/extension_view.php?eid=610)|Yes|PhotoSwipe slideshow uses it's own video implementation|