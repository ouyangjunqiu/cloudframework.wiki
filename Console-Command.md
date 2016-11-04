### 创建命令行入口文件，system/index.php

~~~
<?php
use cloud\Cloud;

include dirname(dirname(__FILE__))."/library/cloud/bootstrap.php";

$app = Cloud::createConsoleApplication();
$app->run();
exit;
~~~


### 创建模块命令controller，system/modules/main/cli/DefaultController.php

~~~
<?php
namespace application\modules\main\cli;
use cloud\core\cli\Controller;

class DefaultController extends Controller
{
    public function actionIndex(){

    }

}
~~~

### 运行

~~~
ou@ubuntu:system$ php index.php main:default:index
ou@ubuntu:system$ php index.php main:default:index --arg=xx
~~~