# Komponenty pro SimpleWAMP

Samostatné balíčky Apache, PHP, MariaDB a phpMyAdmin pro [SimpleWAMP](https://github.com/IDzOR/SimpleWAMP), přenosné lokální prostředí WAMP pro Windows. [English](README.md)

Vyžadují SimpleWAMP 0.5.2 nebo novější. ZIP soubory jsou v části [Releases](https://github.com/IDzOR/SimpleWAMP-components/releases).

## Instalace komponenty

1. V SimpleWAMP zastavte oba servery.
2. Smažte starou složku komponenty, například `components/php`.
3. Rozbalte ZIP do složky, ve které je `SimpleWAMP.exe`.
4. Spusťte servery.

Weby, databáze a nastavení zůstanou zachované. Před výměnou MariaDB zazálohujte `data/mysql`: databáze nejde vrátit do starší řady MariaDB.

## Co je v nabídce

Nejnovější verze každé podporované větve podle [`packages.json`](packages.json). Balíčky obsahují stejný zmenšený výběr souborů jako samotný SimpleWAMP a potřebné knihovny Visual C++.

## Kompatibilita

[`components.json`](components.json) obsahuje vydané balíčky: adresu ke stažení, SHA-256, velikost, konec podpory (`eol`) a požadavky (`requires`). V části `tested` jsou kombinace, které spolu běžely na Windows v SimpleWAMP, včetně dotazu z PHP do databáze a přihlášení do phpMyAdminu. Jiné kombinace mohou fungovat, ale nejsou vyzkoušené.

## Licence

Soubory pro sestavení v tomto repozitáři jsou pod GPL-3.0-only. Komponenty mají vlastní licence, viz [THIRD-PARTY.md](THIRD-PARTY.md).
