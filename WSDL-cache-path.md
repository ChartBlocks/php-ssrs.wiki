Setting the WSDL cache path

## Introduction

The default cache path for storing the WSDL file is "/tmp". If you run the library on Windows, or don't have write access to /tmp, you'll get an error like this:

> ( ! ) Fatal error: Uncaught exception 'SSRS_Soap_Exception' with message 'WSDL cache path is not valid' in C:\wamp\www\Reports\library\SSRS\Soap\NTLM.php on line 78
> ( ! ) SSRS_Soap_Exception: WSDL cache path is not valid in C:\wamp\www\Reports\library\SSRS\Soap\NTLM.php on line 78

## How to set the path?

Setting the path is simple enough, although as of version 0.1.5 you have to apply it to the SoapExecution AND SoapService classes.

After creating your instance of SSRS_Report, set the path like this:
```php
<?php
$ssrs = new SSRS_Report('http://localhost/reportserver/', $options);
$ssrs->getSoapExecution()->setCachePath('C:\path\to\writable\folder');
$ssrs->getSoapService()->setCachePath('C:\path\to\writable\folder');
```