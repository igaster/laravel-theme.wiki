Some Breaking Changes have been introduced in version 2.0. If you have installed v1.x then please follow the following steps to upgrade to current version:

## 1. Namespace changed 

Package namespace has been changed from `igaster\laravelTheme` to `Igaster\LaravelTheme`. On a typical setup there are three locations that should be updated:

- Update `providers` array in `config\app.php`. Change decleration from `igaster\laravelTheme\themeServiceProvider::class` to `Igaster\LaravelTheme\themeServiceProvider::class`
- Update `Facades` array in `config\app.php`. Change decleration from `'Theme'=>igaster\laravelTheme\Facades\Theme::class,` to `'Theme'=>Igaster\LaravelTheme\Facades\Theme::class,` 
- If you are using setTheme middleware then you have to update the declaration at `routeMiddleware` array in file `app\Http\Kernel.php`. Change to `'setTheme'=>\Igaster\LaravelTheme\Middleware\setTheme::class,`


## 2. Theme::config() & Theme::configSet

- `Theme::config('key','default')` has been renamed to `Theme:getSetting('key', 'default')`
- `Theme::configSet('key','value')` has been renamed to `Theme:SetSetting('key', 'value')`

## 3. Debug mode:

Debug mode has been deprecated. You can remove the `debug` setting from `config/themes.php` file