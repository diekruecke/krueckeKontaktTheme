# krueckeKontaktTheme - Hugo Theme

## Installation / Einrichtung

1. Hugo Mod init

   ```zsh

   hugo mod init github.com/diekruecke/repositoryadresse
   ```

2. Hugo Modul-Imports in die Config rein

   ```toml
   [module]
   [[module.imports]]
      path = "joly.pw/gohugo-shorturl"
   [[module.imports]]
      path = "github.com/diekruecke/krueckeKontaktTheme"
   ```

3. Theme als Git Submodul importieren

  ```shell
  git submodule add https://github.com/diekruecke/krueckeKontaktTheme themes/krueckeKontaktTheme
  ```

4. Starte den Server mit `hugo server`. Die Module werden automatisch heruntergeladen.

5. Vervollständige die `hugo.yml` mit folgender Beispiel Datei: [DOWNLOAD]( https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/diekruecke/krueckeKontaktTheme/blob/main/hugo.toml ).


---

## Terminal

Starte lokalen DEV Server inkl. Erreichbarkeit via LAN
```zsh
hugo server --bind 0.0.0.0 
```

Hugo Module aktualisieren
```zsh
hugo mod get -u
```

---

## Mehrsprachigkeit

Das Theme unterstützt Deutsch (Standard, unter `/`) und Englisch (unter `/en/`).

- Sprachen richtet jede Seite in ihrer eigenen `hugo.toml` ein (Beispiel unten). Sie stehen absichtlich nicht in der `hugo.toml` des Themes: Hugo würde sie sonst in alle Seiten übernehmen und dort die deutschen Adressen nach `/de/` verschieben.
- Englisches Impressum und englische Datenschutzerklärung liegen in `content_en/` und werden erst durch den Mount in der `hugo.toml` der Seite eingebunden. In `content/` würden sie bei Seiten ohne Spracheinstellung die deutschen Texte ersetzen, weil Hugo dort Englisch als Standard annimmt.
- Eigene englische Inhalte einer Seite liegen neben der deutschen Datei mit der Endung `.en.md`, z. B. `content/_index.en.md`.
- Feste Texte der Layouts stehen in `i18n/de.toml` und `i18n/en.toml`.
- Der Sprachumschalter erscheint automatisch auf jeder Seite, die eine Übersetzung hat.

```toml
defaultContentLanguage = 'de'

[languages]
  [languages.de]
    weight = 1
    languageCode = 'de-DE'

  [languages.en]
    weight = 2
    languageCode = 'en'
    copyright = "&copy; 2026 DieKruecke | [Terms and Conditions (German)](/agb.pdf) | [Withdrawal Form (German)](/widerrufsformular.pdf) | [Legal Notice](/en/legal-notice/) | [Privacy Policy](/en/privacy-policy/)"

    [languages.en.params]
      subtitle = "Audio Engineering | Touring | Project Management"
      socialmedia_hinweis = "Social media is not actively used"
      description = "DieKruecke – professional event technology, touring and project management for events of any size. Reliable, experienced and tailored to your needs – get in touch now!"

[module]
  [[module.mounts]]
    source = 'content'
    target = 'content'

  [[module.mounts]]
    source = 'themes/krueckeKontaktTheme/content_en'
    target = 'content'
    lang = 'en'
```

---

## Buttons

Standard Buttons

```md
Whatsapp
{{< kontakt_button type="whatsapp" href="/l/wa" text="Whatsapp" >}}

Instagram
{{< kontakt_button type="instagram" href="/l/insta" text="Instagram" >}}

Discord
{{< kontakt_button type="discord" href="/l/dc" text="Discord" >}}

Facebook
{{< kontakt_button type="facebook" href="/l/fb" text="Facebook" >}}

Twitch
{{< kontakt_button type="twitch" href="/l/tw" text="Twitch" >}}

Youtube
{{< kontakt_button type="youtube" href="/l/yt" text="Youtube" >}}

Link
{{< kontakt_button type="link" href="https://www.diekruecke.de/" text="Private Kontaktdaten" >}}
{{< kontakt_button type="link" href="/button-test-area" text="Button Test Area" >}}
```

### EMail & Telefon -> Bot Sicher

```md
EMail 
{{< kontakt_button_hidden type="email" href="deine@email.de" text="E-Mail" >}}

Telefon
{{< kontakt_button_hidden type="phone" protocol="tel" href="+1234567890123" text="Mobile" >}}
```

### V-Card

```md
{{< kontakt_button_vcard type="contact" text="Kontakt Speichern" >}}
```

Eine Datei für alle Geräte: `assets/vcard/robin_schroeter.vcf`, erreichbar unter `/vcard/robin_schroeter.vcf`. Die alte Adresse `/vcard/robin_schroeter_apple.vcf` leitet über `static/_redirects` dorthin weiter.

- Auf iPhone und iPad erscheint unter dem Button ein kurzer Hinweis zum Speichern.
- Am Computer lässt sich ein QR-Code aufklappen. Er entsteht beim Build aus Name, Firma, Telefon, E-Mail und Website der vCard. Foto, Adresse, Geburtstag und die Buchhaltungsadresse fehlen darin, damit er gut scannbar bleibt.
- Die Texte dazu stehen in `i18n/` unter `vcard_…`.

---

### EMail & Telefon -> Bot Sicher - ohne Button

EMail Adressen:

```md
{{< data_hide "deine@email.de" >}}  
```

Telefonnummern

```md
{{< data_hide address="+49 123 456 789 00" protocol="tel" >}}  
```

---

### Optionale Dinge

<details>
<summary>Template für neue SVG Dateien</summary>

```svg
<svg viewBox="0 0 XX_width_XX XX_height_XX" class="apple_svg" version="1.1" aria-hidden="true" focusable="false" role="img" xmlns="http://www.w3.org/2000/svg">
  <g fill="currentColor">
    <path d="XXX"/>
    <path d="XXX"/>
  </g>
</svg>
```

</details>

