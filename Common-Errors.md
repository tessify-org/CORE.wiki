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

### ERROR04. [RuntimeException] Symlink .... failed! (Protocol error)

Exit vagrant & virtualbox and start a command prompt with Administrator privileges and restart your homestead instance and try again.

### ERROR05. Class 'Tessify\Core\Providers\CoreServiceProvider' not found

Make sure you have included the submodules, (for now Core could be the only one):
```
cd packages/Tessify/Core
git submodule init
git submodule update
```

### More errors & solutions to be added as they are encountered.