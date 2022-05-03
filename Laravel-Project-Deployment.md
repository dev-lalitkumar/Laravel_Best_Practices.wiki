# LARAVEL Project Deploy Solutions :-

 a) go to **home/** directory in file manager  
 **home/** directory is the parent directory of **public_html/**  
 b) upload your zip & extract it here  
 b) or clone your repository here  
 c) move all file from your prject's directory to **home/** directory  
 d) delete your project's empty directory  
 e) move all files from **public/** directory to **public_html/** directory  
 f) add these lines in ***public_html/index.php**  
```
// set the public path to this directory
$app->bind('path.public', function() {
    return __DIR__;
});
```
just below this line  
```
$app = require_once __DIR__.'/../bootstrap/app.php';
```
 g) update your **.env** file   
DATABASE_NAME =   
DATABASE_USER =   
DATABASE_PASS =     
 
 h) connect ssh & run the following commands  
```
$ composer install
$ php artisan key:generate
$ php artisan migrate:fresh
$ php artisan storage:link
$ php artisan optimize
```   
## @ go & get your website :-)

Thanks for reading this document let me know your queries/suggestions.

