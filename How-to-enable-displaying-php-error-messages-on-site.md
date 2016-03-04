Temporary displaying of PHP errors is important and helpful for solving different problems on the website. For example:

* Blank page will be displayed instead of content on your site or
* 500 Error message will be displayed.

Displaying blank page is mostly caused by some PHP error in the code. If error reporting is on (displaying PHP errors is enabled) then it is very easy to find the error and solve the problem.

You can set PHP error reporting on in **php.ini** file (in case you have access to this file). Set the following lines:
```
error_reporting  =  E_ALL
display_errors = On
```

refer to: http://www.phoca.cz/documents/16-joomla/336-how-to-enable-displaying-php-errors-on-site