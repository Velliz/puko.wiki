#Getting Started

Before usage, like other framework. You need to do a configuration in **Config->dbconfig.php** directory.
```PHP
return array(
    'dbType' => 'MySQL',
    'host' => 'localhost',
    'user' => 'root',
    'pass' => '',
    'dbName' => 'puko',
);
```

#Controllers

Like another MVC PHP framework, puko have a controller that located in **Controllers** directory. You can assign a PHP class here with Camel Case rule like **StupidlyCaseManager.php**

```PHP
use Puko\Core\Presentation\Html\View;

class StupidlyCaseManager extends View
{
    private $id;
    function __construct($vars, $authCode)
    {
        parent::__construct($authCode);
        $this->id = $vars;
    }
    function main()
    {
    }
}
```
Accessible from http://localhost/yourproject/stupidlycasemanager

###Controller Type

Controller have 2 flavours to describe how the result will outcome. **View** and **Service**

If you want a html output extends your controller class to View
```PHP
use Puko\Core\Presentation\Html\View;

class StupidlyCaseManager extends View
{
}
```
If you want a json output extends your controller class to Service
```PHP
use Puko\Core\Presentation\Json\Service;

class StupidlyCaseManager extends Service
{
}
```

###Functions

If want to display or outputing data whatever its JSON or HTML is done by **return** keywords.
and function naming rules still same with Camel Case rule to like **FileUpload**.
Puko also reads your PHP docs command with # key. In this case we added a PageTitle called Upload your file. You can specify {!PageTitle} in the Html view to render the values.

```PHP
/**
 * #PageTitle Upload your file
 */
function FileUpload
{
    $vars = array(
            'PageTitle' => 'Contoh Judul',
            'BlockedCondition' => true,
            'TestItems' => array(
                array('TheValue' => 'Test 1'),
                array('TheValue' => 'Test 2'),
                array('TheValue' => 'Test 3')
                ),
            'render' => true
    );
    
    return $vars;
}
```
And after Method execution finished, Puko core will automatically search for View file if the controllers extends View. The view is categorized in  **Assets->html->yourcontrollername->yourmethodname.html** 
Reffer in this example will be **Assets->html->stupidlycasemanager->fileupload.html** and the View file can be like this :
 
```HTML
<html>
<head>
    <title>{!PageTitle}</title>
    <!--@css{bootstrap.min,datatable}-->
    <!--@js{jquery.min,datatable.min}-->
</head>
<body>
{!somekey}

<p>
    <!--{!!BlockedCondition}-->
    <span>Test Only</span>
    <!--{/BlockedCondition}-->

    <!--{!TestItems}-->
        <span>{!TheValue}</span><br>
    <!--{/TestItems}-->
</p>

<!--{!render}-->
<h2>Test Render</h2>
<!--{/render}-->

</body>
</html>
```

If you including CSS or javascript in the project, you can store them to **Extensions** folder.

**Example cooming soon.**