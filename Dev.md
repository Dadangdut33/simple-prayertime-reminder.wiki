<img src="https://raw.githubusercontent.com/Dadangdut33/simple-prayertime-reminder/f71e0e75eee6b8b077c36ba4daaebc9465f3ef7b/.erb/img/erb-banner.svg" width="100%" />
<p>
  This app is developed using Electron React Boilerplate. It uses <a href="https://electron.atom.io/">Electron</a>, <a href="https://facebook.github.io/react/">React</a>, <a href="https://github.com/reactjs/react-router">React Router</a>, <a href="https://webpack.js.org/">Webpack</a> and <a href="https://www.npmjs.com/package/react-refresh">React Fast Refresh</a>.
</p>

## Starting Development

This app uses typescript as its main language, so make sure you have typescript installed. \
Install all the packages:
```
npm install
```

Start the app in the `dev` environment:

```bash
npm start
```

Note: If the hot reload fail to reload all you need to do is force stop and run the app again.

## Packaging for Production

I compile the app on a Windows Machine, for the Linux version I used WSL to package the apps. \
To package apps for the local platform:

```bash
npm run package
```

This will compile the app into the `release` folder. 

**To compile the app into a certain architecture/platform**, you can add extra options to the `package` command, ex:

```bash
npm run package --win --ia32

# If npm does not work, try to use yarn
yarn package --win --ia32

# Linux example
yarn package --linux tar.gz zip

# Linux 32-bit
yarn package --linux tar.gz zip --ia32
``` 

The [official electron builder website](https://www.electron.build/cli) have more detailed guides about compiling this.

## Electron React Boilerplate Docs

See Electron React Boilerplate [docs and guides here](https://electron-react-boilerplate.js.org/docs/installation)

## Package.json

This contains most of the build info, prettier config is also located here.

## Architecture

Electron React boilerplate provides an easy-to-use code architecture. It is basically divided into 2 parts (frontend = renderer, backend = main). Most of the processes are handled in the backend/server, which includes the reminder interval, IPC, app tray, etc. 

## Preload

Electron React boilerplate already adds a preload that contains some ipcrenderer method, I only modified and add some adjustments. Read more about code exposing [here](https://www.electronjs.org/docs/latest/api/context-bridge)

## IPC

IPC (Inter Process Communication) is basically a bridge/a way for the frontend and backend to communicate. It is split between [ipcMain](https://www.electronjs.org/docs/latest/api/ipc-main) and [ipcRenderer](https://www.electronjs.org/docs/latest/api/ipc-renderer).

## UI

For the user interface, I used Material UI because of its modern look and features. The UI is made using MUI core and MUI X for the calendar. Read their docs [here (MUI Core)](https://mui.com/material-ui/getting-started/installation/) [MUI X](https://mui.com/x/advanced-components/)