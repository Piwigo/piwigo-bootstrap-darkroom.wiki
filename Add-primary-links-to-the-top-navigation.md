###  1. Configure links
The list of (extenal) links can be configured in _local/config/config.inc.php_ (e.g. with LocalFiles Editor -> Custom configuration)

See https://github.com/Piwigo/Piwigo/blob/master/include/config_default.inc.php#L133 for documentation.

Example:
```
$conf['links'] = array(
  'https://google.com' => 'Google',
  'https://facebook.com' => 'Facebook',
  );
```
### 2. Create a template overide for menubar_links.tpl
```
mkdir template-extensions/bootstrap_darkroom
cp themes/bootstrap_darkroom/template/menubar_links.tpl template-extensions/bootstrap_darkroom/
```

Now edit _template-extensions/bootstrap_darkroom/menubar_links.tpl_ to look as follows:
```
{foreach from=$block->data item=link}
  <li class="nav-item">
    <a href="{$link.URL}" class="nav-link"{if isset($link.new_window)} onclick="window.open(this.href, '{$link.new_window.NAME}','{$link.new_window.FEATURES}'); return false;"{/if}>{$link.LABEL}</a>
  </li>
{/foreach}
```
### 3. Activate the template override
Go to Administration -> Configuration -> Templates and select:
- adjusted template: bootstrap_darkroom/menubar_links.tpl
- original: menubar_links.tpl
- connected theme: bootstrap_darkroom

### Structures
It's possible to create structures by insterting the html code in _template-extensions/bootstrap_darkroom/menubar_links.tpl_. 
- Configure at least one link in ```$conf['links']``` as shown above, so the menu gets activated
- Remove the ```{foreach}..{/foreach}``` loop code
- Add your own (hardcoded) structure using bootstrap 4.x nav syntax