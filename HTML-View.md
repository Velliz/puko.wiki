Puko use **.html** file for view. So if you want to do styling or scripting:
```
<!--@css{bootstrap.min,datatable}-->
<!--@js{jquery.min,datatable.min}-->
```
And the **.html** file has always have their partners. **.css** and **.js** located in Assets

For data Boilerplates, you can print data returned by Controller class like this:
```
{!value} "print simple single value"
{!loop} {!value} {/loop} "print value on array"
{!!condition} {/condition} "blocked condition"
```

And from version 9.3 puko also supporting master tempates.
you can specify a master html in Assets/templates/master/html
Example :
```HTML
<!DOCTYPE html>
<html>
<head>
    <title>{!PageTitle}</title>
    <!--@css{bootstrap.min,adminlte/AdminLTE.min}-->
</head>
<body>
{CONTENT}
</body>
```
The layout will placed replacing the {CONTENT}.