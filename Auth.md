## Install

+ Copy `auth` folder  to `/app/classes`
+ To create user table, copy `001_auth_create_users.php` and `002_auth_create_usersinfo.php` to `/app/migrations` dir.
+ Using own `auth.php` and `simpleauth.php` config files.
+ Are you sure you created and connected to db.
+ Run following cmd to execute creating tables that Auth class will use.

```cmd
$ php oil refine migrate
$ php oil console
Fuel 1.7.3 - PHP 5.5.15 (cli) (Jul 23 2014 14:58:09) [WINNT]
>>> Auth::create_user('admin','admin','admin@ex.com',100,array('FullName'=>'Administrator'))
1
```

## Usage
http://fuelphp.com/docs/packages/auth/simpleauth/usage.html