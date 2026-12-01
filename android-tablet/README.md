# OpenTTD Tablet (Android)

Úprava neoficiálního Android portu OpenTTD 14.1 (pelya/openttd-android) pro 10" tablet s perem.

## Jak získat APK
**Nejjednodušší (přímo v tabletu):** otevřete
https://github.com/Lachtyc/openttd-android/releases/latest/download/OpenTTD-Tablet.apk
– vždy stáhne nejnovější sestavení.

Alternativně přes Actions:
1. Na GitHubu otevřete záložku **Actions** → **Android APK (tablet)**.
2. Klikněte na poslední úspěšný běh (zelená fajfka).
3. Dole v sekci **Artifacts** stáhněte `OpenTTD-Tablet-APK` (zip), rozbalte a APK nainstalujte do tabletu.

Aplikace má vlastní ID `org.openttd.tablet`, takže nekoliduje s verzí z Google Play / F-Droidu.

## Podpisový klíč
`tablet.keystore.b64` (base64) je stálý klíč pro tuto osobní sestavu, aby šlo novější verze instalovat přes starší bez ztráty uložených her.
Je to klíč jen pro soukromé použití, ne pro distribuci.
