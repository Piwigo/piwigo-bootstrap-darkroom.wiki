# CSS
To add custom CSS, use **Administration -> Themes -> Bootstrap Darkroom -> Configuration -> Bootstrap Default settings tab -> Custom CSS**, rather than Local Files editor. This ensures the custom CSS is applied in correct order after all the Bootstrap stuff.

# Javascript
To add custom javascript, write a personal plugin in Administration -> Plugins -> LocalFiles Editor -> Personal Plugin.
Here's an example:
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
Don't forget to actually enable the Personal Plugin in Administration -> Plugins