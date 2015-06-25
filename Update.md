# Update WesyerJS

## Update core

To update WesyerJS core, type the following command in your terminal :

```
wy update-core
```

The update will be performed. This can take few seconds.

## Update the core and all modules

If you want to update all modules and WesyerJS, use this command :

```
wy update
```

## Update all modules

If you want to update all modules, use this command :

```
wy update --no-core
```

The ```--no-core``` argument disable the update of the core

## Update one module

If you want to update one module, use this command :

```
wy update <module-name> --no-core
```

For multiple modules (but not all), use :

```
wy update <module1> <module2> <module3> --no-core
```

(separate modules' name by spaces)