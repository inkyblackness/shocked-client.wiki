## Startup

The ```shocked-client``` application is an OpenGL based application and requires an OpenGL 3.2 compatible system.

### Parameters
The application is started with parameters. So, either run it from the command-line (a shell), or create a shortcut with the corresponding parameters.
The required parameter is ```--path```, which requires one argument, and can be repeated several times. This parameter specifies where the ```.res``` files are located. For uses of the vanilla CD-ROM release, this parameter would be specified twice: Once for the CD-ROM data directory, and once for the HD (installation) directory. For modern releases, this parameter may be required only once, as modern releases have all the required files in one directory.

For example, if a modern release is installed under ```D:\games\System Shock```, and the ```.res``` files are in the subfolder ```data```, then the application should be started with
```
shocked-client --path "D:\games\System Shock\data"
```

### Window & Output
The editor opens a window, which can be resized, within which all actions are performed. Should the application be started from the console, this is where any internal output might show up - including errors.

> Should the application crash, these errors may be useful in tracking down any issues.
