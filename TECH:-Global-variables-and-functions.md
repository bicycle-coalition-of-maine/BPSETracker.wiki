# Summary
Global variables are generally undesirable, as their overuse can lead to "spaghetti code". However, there are a few instances in this application, and I stress _few_, where they were the simplest solution, having lower overhead than other solutions such as session variables or configuration parameters.
# Implementation
A "Globals" class was created in _components\Globals.php_, as a child class of the Yii _Component_ class. It contains a single public variable, _$var_, as an array. The class is registered as a component in _config\web.php_, so it is accessible via Yii::$app.
## To set a global variable
    Yii::$app->globals->var['key'] = 'expr';
## To read a global variable
    Yii::$app->globals->var['key']
# Date Formatting
A global function is provided to format a MySQL Date, Time, or DateTime field. This proved to be rather trickier than I would have thought, so the solution is captured in this global function:

    Yii::$app->globals->formatSQLDate($data->field, $format)

The available format codes are those at https://www.php.net/manual/en/function.date.php
# Phone Number Formatting
The BPSE database stores all phone numbers in a standardized format of 10 numeric digits with no punctuation. Formatting is applied when it is displayed, through this function.

    Yii::$app->globals->formatPhone($phoneString, $format)

`$format` is one of the following:
* `(` (207)831-2735
* `-` 207-831-2735
* `.` 207.831.2735

For completeness, the function will also format 7-digit phone numbers, omitting the area code portion.