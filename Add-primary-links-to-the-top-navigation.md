###  Configure links
The list of (extenal) links can be configured in **local/config/config.inc.php** (e.g. with LocalFiles Editor -> Custom configuration)
  See https://github.com/Piwigo/Piwigo/blob/master/include/config_default.inc.php#L133 for documentation.
  Example:
  ```$conf['links'] = array(
       'https://google.com' => 'Google',
       'https://facebook.com' => 'Facebook',
       );
  ```
### Create a template overide for menubar_links.tpl
  ```
  mkdir template-extensions/bootstrap_darkroom
  cp themes/bootstrap_darkroom/template/menubar_links.tpl template-extensions/bootstrap_darkroom/
  ```
  Now edit template-extensions/bootstrap_darkroom/menubar_links.tpl to look as follows:
  ```
  {foreach from=$block->data item=link}
    <li class="nav-item">
      <a href="{$link.URL}" class="nav-link"{if isset($link.new_window)} onclick="window.open(this.href, '{$link.new_window.NAME}','{$link.new_window.FEATURES}'); return false;"{/if}>{$link.LABEL}</a>
    </li>
  {/foreach}
  ```
### Activate the template override
  Go to Administration -> Configuration -> Templates and select:
  - adjusted template: bootstrap_darkroom/menubar_links.tpl
  - original: menubar_links.tpl
  - connected theme: bootstrap_darkroom


