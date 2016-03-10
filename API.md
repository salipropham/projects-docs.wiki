## Returning list
```php 
   # no content 
   return null;
   return array();
   return false;
   # only data 
   return $data;
   # with custom error code
   return \Response::forge($data,201);
```