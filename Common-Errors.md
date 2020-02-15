## Introduction

This page is dedicated to common Laravel or application specific errors that can occur and their solutions.

### ERROR01. Homepage renders but routes get 404'd

Mod rewrite is not working.

### ERROR02. All pages render white
### ERROR03. Permission denied when writing to laravel.log

Storage is unwritable, run the following commands as root in the project's root dir.

```
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```

### More errors & solutions to be added as they are encountered.