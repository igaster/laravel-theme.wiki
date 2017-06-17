## Configure a theme with a `themes.json` file

**Tip:** You can use `theme:create` command to create a theme. These are the manual steps:

Into your views path create a new folder and then create a `theme.json` file with some configuration:

```
{
  "name"        : "THEME_NAME",
  "asset-path"  : "ASSET_PATH",
  "views-path"  : "VIEWS_PATH",
  "extends"     : "THEME_PARENT"
}
```

Important notes:

- THEME_NAME the name of your theme. Can be any string.
- ASSET_PATH is relative to public path. You should create this folder too!
- VIEWS_PATH should be your current folder. If you set to another value it will be ignored. The purpose of this setting is to provide some info to the `theme:package` command if you want to make a distirbutable theme package
- THEME_PARENT is the name of the parent theme. Set it to `null` if this is a stand-alone theme
- You can add any additionaly configuration into the json file. You may access to your own settings with `Theme:getSetting('key')` & `Theme:setSetting('key','value')` at runtime.

## Configure a theme within the `config/themes.php` file

Heads up: Defining a theme is completely optional. You may not touch the config file as long as the defaults fits you! 
If you want more control then you can define your themes in the `themes` array in [config/themes.php](https://github.com/igaster/laravel-theme/blob/master/src/config.php). 
The format for every theme is very simple:

```php
// Select a name for your theme
'theme-name' => [

    /*
    |--------------------------------------------------------------------------
    | Theme to extend. Defaults to null (=none)
    |--------------------------------------------------------------------------
    */
    'extends'       => 'theme-to-extend',

    /*
    |--------------------------------------------------------------------------
    | The path where the view are stored. Defaults to 'theme-name' 
    | It is relative to 'themes_path' ('/resources/views' by default)
    |--------------------------------------------------------------------------
    */
    'views-path'    => 'path-to-views',
    
    /*
    |--------------------------------------------------------------------------
    | The path where the assets are stored. Defaults to 'theme-name' 
    | It is relative to laravels public folder (/public)
    |--------------------------------------------------------------------------
    */
    'asset-path'    => 'path-to-assets',

    /*
    |--------------------------------------------------------------------------
    | Custom configuration. You can add your own custom keys.
    | Use Theme::getSetting('key') & Theme::setSetting('key', 'value') to access them
    |--------------------------------------------------------------------------
    */
    'key'           => 'value', 
],
```
all settings are optional and can be omitted. Check the example in the configuration file... 
If you are OK with the defaults then you don't even have to touch the configuration file. If a theme has not been registered then the default values will be used!