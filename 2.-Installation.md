**Important:** Note that you **MUST** use at least **Laravel v11** to use **webregulate/laravel-administration**.

1. Require the package with composer:
```bash
composer require webregulate/laravel-administration "dev-main"
```

2. Install with the built in command and follow the steps:
```bash
php artisan wrla:install
```
Note that installing will publish a few assets which will be added to your project and mentioned in your terminal, you will also be asked if you want to run the migrations, and also whether you like to create a master user, which are necessary to use WRLA:
![image](https://github.com/Zephni/wr-laravel-administration/assets/4312475/5e3463b3-d7c6-44c2-85fe-d9f0ac153892)

3. You can now access the administration section by heading to "**{your app url}/wr-admin**"

4. While installing, WRLA will create a config file here **config/wr-laravel-administration.php**, feel free to edit this as you wish, one of the first things you may want to change is the route url for the admin section itself, which is the first key => value in the configuration file:
```bash
'base_url' => 'wr-admin',
```

5. Now you are ready to add Manageable Models (Either create new models to manage within your new administration section or use them to setup models that already exist in your project)

_**Note:** if you wish to create other users from your terminal you can run:_