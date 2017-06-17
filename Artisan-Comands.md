### List installed themes

- `artisan theme:list`: Will show a list of your installed themes

### Create a new theme

- `artisan theme:create <theme-name>`: Will create a new theme.

This is an example:

```
artisan theme:create

 Give theme name:
 > dummyTheme

 Where will views be located [Default='dummyTheme']?:
 > dummyTheme

 Where will assets be located [Default='dummyTheme']?:
 > dummyTheme

 Extends an other theme? (yes/no) [no]:
 > y

 Which one:
  [0 ] Main Theme
  [1 ] Some other Theme
 > 0

Summary:
- Theme name: dummyTheme
- Views Path: ../laravel-app/resources/themes/dummyTheme
- Asset Path: ../laravel-app/public/dummyTheme
- Extends Theme: Main Theme

 Create Theme? (yes/no) [yes]:
```

### Remove a theme

- `artisan theme:remove <theme-name>`: Will delete theme view & asset folders.

### Create a theme package

- `artisan theme:package`: A distirbutable theme archive will be created.

Theme packages are archives that contain both the Views & Assets folder of a Theme. You may distribute a theme as a package and install it to any laravel application. Theme packages will be saved into `storage/themes` path.

### Install a theme package

- `artisan theme:install`: Will instal a theme from a theme package. Views & Assets folders will be created for the theme.