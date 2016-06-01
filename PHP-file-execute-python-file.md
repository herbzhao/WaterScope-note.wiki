### Run python script from PHP
```html

<?php if (isset($_POST['button'])) { exec('test.py'); } ?>
<form action="" method="post">
    <button type="submit" name="button">Run Python</button>
</form>


```

### Take values from PHP to python
```php
exec ( "/path/to/python/script.py $var1 $var2 $var3" );

```
```python
import sys

print sys.argv[1] # first parameter
print sys.argv[2] # second parameter
print sys.argv[3] # third parameter
# sys.argv[0] contains the name of your script, that is why you start with index 1.
```