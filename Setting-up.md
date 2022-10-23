View files will have the `.t.php` extension and be placed in configured source path. They will be refered by their relative name, without extension and without source path prepended.

```
<\?php
use PhpTemplates\Config;
use PhpTemplates\EventHolder;
use PhpTemplates\Template;

$cfg = new Config('default', __DIR__);
$eventHolder = new EventHolder();
$viewFactory = new Template(__DIR__.'/cached', $cfg, $eventHolder);

$view = $viewFactory->makeRaw('<h1>Hello {{ $world }}</h1>', ['world' => 'Php Templates']);
$view->render();
```
```
 
<h1>Hello Php Templates</h1> 
```