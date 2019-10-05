# Summary
This topic demonstrates the preferred coding technique for displaying many-to-many (M2M) relationships in views, including the display of other attributes on the junction table if necessary. For example, People and Organizations have a M2M relationship, with Title being an attribute on the Contact junction table. People and Organizations also have a M2M relationship with Events.
# Overview
The M2M relation is defined in each participating model class as a combination of a hasMany() and viaTable() function. On the detail view of the primary table, after the DetailView widget, the one-to-many records of the related table are shown in a GridView. The only problem with this is that the junction table is invisible to the view, so if it necessary to display attributes from the junction table, additional work is needed to get them. In the secondary table's GridView, we write a callback function for each row, which gives us access to the secondary table's primary key, but there is no way to get back to the first table's primary key. For that reason, the primary table's controller stores that value in a "global variable" using the [Globals component](https://github.com/bicycle-coalition-of-maine/BPSETracker/wiki/Global-variables-and-functions). So the GridView column retrieves it from there, and now having both primary keys, can find the junction table record with that combination, and finally retrieve other needed attributes from it.
# Implementation
## Basic many-to-many relationships
To implement a basic M2M relationship, the following steps are needed:
### Define the relationship
In the primary key's model class, define the relation as a "get" function with the name you want to use, similar to the following example for organization contacts. This example is from the Person class, defining a relationship through the contact table to the Organization table:

    public function getOrganizations()
    {
        return $this->hasMany(Organization::className(), ['pkOrgID' => 'fkOrgID'])
                ->viaTable('contact', ['fkPersonID' => 'pkPersonID']);
    }
### Pass the records from the controller to the detail view
In addition to passing the primary table record as the model, pass the related secondary record set using an ArrayDataProvider, such as:

    return $this->render('view', [
        'model' => $model,
        'orgs' => new ArrayDataProvider([ 'allModels' => $model->organizations ]),
    ]);
Note that the controller has to provide a "use" statement for the ArrayDataProvider.

    use yii\data\ArrayDataProvider;
Also, $model may not be defined separately in the controller, but it is more efficient to do so, so that it can be reused in the ArrayDataProvider call:

    $model = $this->findModel($id);
### Display the secondary records
To display the secondary records in a GridView on the primary table's detail view, simply use the variable passed from the controller. For example:

        echo GridView::widget([
            'dataProvider' => $orgs,
            'columns' => [ 'name', 'city' ]
        ]); 
## Retrieving junction table attributes
If there are additional attributes on the junction table to be shown, the following steps are needed:
### Save the primary table's primary key
To allow the second table's records to "remember" the first table's primary key, we record it as a "[global variable](https://github.com/bicycle-coalition-of-maine/BPSETracker/wiki/Global-variables-and-functions)". This example is from the PersonController's actionView($id) method, prior to the render() call:

    Yii::$app->globals->var['fkPersonID'] = $id;
### Display the junction table attribute
In the view's GridView column set, use a callback function to return a junction table row with the two keys, one from the current secondary row, and the other from the first table's key we saved in a global variable:

        echo GridView::widget([
            'dataProvider' => $orgs,
            'columns' => [
                'name',
                [
                    'label' => 'Title',
                    'value' => function ($data) {
                        return (Contact::find()
                                ->where([
                                    'fkPersonID' => Yii::$app->globals->var['fkPersonID'],
                                    'fkOrgID' => $data->pkOrgID
                                    ])
                                ->one()
                               )->title;
                    }
                ],
                'city'
                ]
        ]); 
You will probably have to declare the model file of the junction table, for example,

    use app\models\Contact;

### Multiple junction table attributes
The best technique for retrieving multiple junction table attributes is currently left to a future exercise. :-)