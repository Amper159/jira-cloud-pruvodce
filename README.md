# Průvodce JIRA Cloud

Interaktivní český obrázkový průvodce pro běžnou práci v JIRA Cloud. Je určený začátečníkům i lidem, kteří JIRA používají pravidelně.

## Co průvodce obsahuje

- 8 návodů krok za krokem, včetně klonování, propojování a blokování požadavků
- vyhledávání a filtrování podle zkušeností
- samostatné screenshoty pro jednotlivé kroky
- krátké české video ke klonování, titulky a textový přepis
- uložení postupu a oblíbených návodů v prohlížeči

## Struktura

- `dist/` – hotová statická webová verze připravená k nasazení
- `dist/assets/` – screenshoty, video, plakát a titulky
- `.openai/hosting.json` – konfigurace publikování v Sites

Tento repozitář obsahuje export hotového webu. Samostatné zdrojové soubory původního vývojového projektu v tomto exportu nejsou.

## Publikování na Cloudflare Pages

V Cloudflare Pages nahrajte obsah složky `dist` jako statický web. V tomto repozitáři není potřeba spouštět build příkaz ani instalovat balíčky.

## Poznámka

Rozhraní a názvy akcí v JIRA Cloud se mohou lišit podle projektu, oprávnění a konfigurace organizace.
