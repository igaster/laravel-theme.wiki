Some Breaking Changes have been introduced in version 2.0. If you have installed v1.x then please follow the following steps to upgrade to current version:

## 1. Namespace changed 

Package namespace has been changed from `igaster/laravelTheme` to `Igaster/LaravelTheme`. 

## 2. Theme::config() & Theme::configSet

- Theme::config('key','default') has been renamed to Theme:getSetting('key', 'default')
- Theme::configSet('key','value') has been renamed to Theme:SetSetting('key', 'value')

