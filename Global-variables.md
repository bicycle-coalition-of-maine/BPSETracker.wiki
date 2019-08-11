# Summary
Global variables are generally undesirable, as their overuse can lead to "spaghetti code". However, there are a few instances in this application, and I stress _few_, where they were the simplest solution, having lower overhead than other solutions such as session variables or configuration parameters.
# Implementation
A "Globals" class was created in _components\Globals.php_, as a child class of the Yii _Component_ class. It contains a single public variable, _$var_, as an array. The class is registered as a component in _config\web.php_, so it is accessible via Yii::$app.
## To set a global variable
    Yii::$app->globals->var['key'] = 'expr';
## To read a global variable
    Yii::$app->globals->var['key']

