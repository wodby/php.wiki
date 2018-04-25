# Measure script performance

```php
$time = microtime(true);
$mem = memory_get_usage();
 
// Some calculations...
 
$time = microtime(true) - $time;
$mem = memory_get_usage() - $mem;
 
echo sprintf('Spent: %1.3f sec', $time / 100), PHP_EOL;
echo sprintf('Memory usage: %1.3f MB', $mem / 1024 / 1024), PHP_EOL;
```