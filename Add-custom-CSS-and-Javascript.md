# CSS
## Using LocalFiles Editor plugin
You can add custom CSS using LocalFiles Editor Plugin -> Custom CSS tab

## Using Boostrapdefault's local CSS feature
In **Administration -> Themes -> Bootstrap Darkroom -> Configuration -> Bootstrap Default settings tab -> Custom CSS** you can add CSS directly, or upload it to local/bootstrapdefault/custom.css.

# Javascript
## Using local_head.tpl file
You can add custom javascript code by placing a file called 'local_head.tpl' in `themes/bootstrap_darkroom/`.

This file is persistent, will not be overwritten by theme updates, and uses the standard template syntax, like so:
```
{footer_script require='jquery'}
$(document).ready(function() {
  console.log('Hello!');
});
{/footer_script}
```
This way you can also add local javascript files easily. This example assumes a .js file placed into ''local/mystuff/feature.js''
```
{combine_script id='mystuff-feature.js' path='local/mystuff/feature.js' require='jquery' load='footer'}
```
## Using Personal Plugin
Another way is to write a personal plugin.

1. Go to Administration -> Plugins -> LocalFiles Editor -> Personal Plugin
2. Paste this code somewhere between the `<?php` ... `?>` tags:

```
add_event_handler('init', 'add_my_custom_js');
function add_my_custom_js() {
  global $template;

  //heredoc multiline, take care
  $script_content = <<<EOT

$(document).ready(function() {
  console.log('document ready!')
})

EOT;
  $template->block_footer_script(array('require' => 'jquery'), $script_content);
}
```
The javascript code needs to be between the `<<<EOT`...`EOT`.

Don't forget to actually enable the Personal Plugin in Administration -> Plugins