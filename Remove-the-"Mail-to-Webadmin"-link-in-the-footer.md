To remove that link, use a [custom plugin](https://github.com/tkuther/piwigo-bootstrap-darkroom/wiki/Add-custom-CSS-and-Javascript#using-personal-plugin):
```
add_event_handler('loc_end_page_tail', 'removecontact');
function removecontact() {
  global $template;
   
  $template->clear_assign('CONTACT_MAIL');
}
```