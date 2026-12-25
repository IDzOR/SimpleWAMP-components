# SimpleWAMP components

Separate Apache, PHP, MariaDB and phpMyAdmin packages for [SimpleWAMP](https://github.com/IDzOR/SimpleWAMP), a portable local WAMP environment for Windows. [Česky](README.cs.md)

They require SimpleWAMP 0.5.2 or newer; PHP 8.1 and older and phpMyAdmin 4.9 require 0.6.0. Download the ZIP files from [Releases](https://github.com/IDzOR/SimpleWAMP-components/releases).

## Install a component

SimpleWAMP 0.6.0 and newer downloads PHP on its **PHP versions** page, no manual steps are needed. For the other components, or for an older SimpleWAMP:

1. Stop both servers in SimpleWAMP.
2. Delete the old component folder, for example `components/apache2`.
3. Extract the ZIP into the folder with `SimpleWAMP.exe`.
4. Start the servers.

Sites, databases and settings are kept. Back up `data/mysql` before replacing MariaDB: databases cannot return to an older MariaDB series.

## What is offered

The newest version of each supported branch, listed in [`packages.json`](packages.json).

PHP 5.6 to 8.1 no longer receives security fixes and is offered only for testing old sites on your own computer. phpMyAdmin 4.9 is for PHP 5.6 to 7.1, which the current series does not support.

The packages contain the same reduced set of files as SimpleWAMP itself and the Visual C++ runtime they need.

## Compatibility

[`components.json`](components.json) lists the published packages: download address, SHA-256, size, end of upstream support (`eol`) and what each package `requires`. `tested` lists the combinations that ran together on Windows in SimpleWAMP, including a database query from PHP and a phpMyAdmin login. Other combinations may work but were not tested.

## Licenses

The build files in this repository are GPL-3.0-only. The components keep their own licenses, see [THIRD-PARTY.md](THIRD-PARTY.md).
