# Building Powder Remote

**In normal circumstances, it should be as easy as just doing ``npm install``, but for NW.js and Electron apps, you would also require to rebuild the ``deasync`` module** (keep in mind that ``powder-remote`` can still be used asynchronously without this module you would only need to use a callback function on every method request).

***

**In order to build the module for NW.js use:**

    cd node_modules/powder-remote/node_modules/deasync
    npm install -g nw-gyp
    nw-gyp configure --target=0.12.3 --arch=ia32
    nw-gyp build

*Where ``target`` is your NW.js version and ``arch`` is ``ia32`` or ``x64`` depending if you have ``32bit`` or ``64bit`` NW.js*

***

**Additional step for NW.js on Windows:** If you changed the NW.js executable name from ``nw.exe``, then ``deasync.node`` cannot load the necessary dependencies from ``nw.exe`` anymore, to fix this, [download rename-import-dll](https://github.com/ironSource/rename-import-dll/releases), save ``rid.exe`` to your app's root directory, open a command prompt from your app folder and use:

```
rid.exe node_modules/powder-remote/node_modules/deasync/build/Release/deasync.node nw.exe app.exe
```

*Where ``app.exe`` is your new app executable name*

***

**In order to rebuild the module for Atom / Electron use:**

    cd node_modules/powder-remote/node_modules/deasync
    npm install -g node-gyp
    node-gyp build --runtime=electron --target=0.3.3 --arch=ia32

*Where ``target`` is your Electron version and ``arch`` is ``ia32`` or ``x64`` depending if you have ``32bit`` or ``64bit`` Electron*
