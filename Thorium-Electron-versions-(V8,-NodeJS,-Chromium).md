* https://github.com/electron/electron/blob/main/docs%2Fbreaking-changes.md
* https://chromium-review.googlesource.com/c/chromium/src/+/5734361

> MacOS 10.15 (Catalina) is no longer supported by Chromium. Older versions of Electron will continue to run on Catalina, but MacOS 11 (Big Sur) or later will be required to run Electron v33.0.0 and higher.
> Bumped the launch requirement to macOS 11, but bump the deployment target also to 11.0 to allow removal of code
that supports 10.15.

* https://github.com/electron/electron/blob/main/README.md#platform-support
* https://www.electronjs.org/blog/windows-7-to-8-1-deprecation-notice

Release train:

* Thorium `v3.1.0` ( https://github.com/edrlab/thorium-reader/releases/tag/v3.1.0 ) => Electron `v34` ( https://github.com/edrlab/thorium-reader/blob/v3.1.0/package.json#L380 ) => V8 `v13`, Node `v20`, Chromium `v132` ( https://github.com/electron/electron/releases/tag/v34.0.0 )
* ...
* Thorium `v3.0.0` ( https://github.com/edrlab/thorium-reader/releases/tag/v3.0.0 ) => Electron `v30` ( https://github.com/edrlab/thorium-reader/blob/v3.0.0/package.json#L375 ) => V8 `v12`, Node `v20`, Chromium `v124` ( https://github.com/electron/electron/releases/tag/v30.0.0 )
* ...
* Thorium `v2.4.2` ( https://github.com/edrlab/thorium-reader/releases/tag/v2.4.2 ) => Electron `v30` ( https://github.com/edrlab/thorium-reader/blob/v2.4.2_hotfix/package.json#L354 ) => V8 `v12`, Node `v20`, Chromium `v124` ( https://github.com/electron/electron/releases/tag/v30.0.0 )
* ...
* Thorium `v2.4.1` ( https://github.com/edrlab/thorium-reader/releases/tag/v2.4.1 ) => Electron `v29` ( https://github.com/edrlab/thorium-reader/blob/v2.4.1/package.json#L354 ) => V8 `v12`, Node `v20`, Chromium `v122` ( https://github.com/electron/electron/releases/tag/v29.0.0 )
* ...
* Thorium `v2.4.0` ( https://github.com/edrlab/thorium-reader/releases/tag/v2.4.0 ) => Electron `v29` ( https://github.com/edrlab/thorium-reader/blob/v2.4.0/package.json#L354 ) => V8 `v12`, Node `v20`, Chromium `v122` ( https://github.com/electron/electron/releases/tag/v29.0.0 )
* ...
* Thorium `v2.3.0` ( https://github.com/edrlab/thorium-reader/releases/tag/v2.3.0 ) => Electron `v25` ( https://github.com/edrlab/thorium-reader/blob/v2.3.0/package.json#L358 ) => V8 `v11`, Node `v18`, Chromium `v114` ( https://github.com/electron/electron/releases/tag/v25.0.0 )
* ...
* Thorium `v2.2.0` ( https://github.com/edrlab/thorium-reader/releases/tag/v2.2.0 ) => Electron `v21` ( https://github.com/edrlab/thorium-reader/blob/v2.2.0/package.json#L354 ) => V8 `v10`, Node `v16`, Chromium `v106` ( https://github.com/electron/electron/releases/tag/v21.0.0 )