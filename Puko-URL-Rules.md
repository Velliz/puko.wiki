**URL Routing**

> **Warning** : This URL Rules is only applicable Apache server.

Basic URL routing examples :

localhost/example/ **will search method and view with name 'main'**
```PHP
class Example extends View 
{
    function main()
    {
    }
}
```

localhost/example/fileupload/
```PHP
class Example extends View 
{
    function FileUpload()
    {
    }
}
```

localhost/example/fileupload/12/1/8
```PHP
class Example extends View 
{
    function FileUpload($idfile, $batch, $group)
    {
        $idfile = 12;
        $batch = 1;
        $group = 8;
    }
}
```
localhost/example/4/fileupload/12/1/8 **"vars accepts [0-9] only"**
```PHP
class Example extends View 
{

    function __construct($vars, $authcode)
    {
        parent::__construct($authcode);
        $vars = 4;
    }

    function FileUpload($idfile, $batch, $group)
    {
        $idfile = 12;
        $batch = 1;
        $group = 8;
    }
}
```