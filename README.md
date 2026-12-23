# AppsDevelopment: web pro všechny moje appky

Veřejné stránky, které App Store a Google Play vyžadují u každé appky: **zásady ochrany soukromí** a **podporu**. K tomu krátká stránka o appce a u RallyMixu prohlížeč turnaje, na který vedou QR kódy.

Web běží na GitHub Pages: **https://jakubkubesa.github.io/AppsDevelopment/**

## Struktura

```
index.html            přehled všech appek (jedna karta = jedna appka)
assets/site.css       společný vzhled všech stránek (barvu appky nastavuje <body style="--accent:…">)
rallymix/
  index.html          prohlížeč turnaje pro hráče (QR odkazy) + stránka o appce
  privacy.html        zásady ochrany soukromí
  support.html        podpora a časté dotazy
  icon-192.png
buttondeck/
  index.html          stránka o appce
  privacy.html
  support.html
  icon-192.png
beepwise/             stejně jako buttondeck (zásady zmiňují Apple Zdraví)
barometer/            Barometric Pressure Alerts: stejně, zásady a podpora i japonsky (Apple Zdraví, poloha)
_template/            šablona pro další appku (na webu se nezveřejní)
```

## Adresy do App Store Connect a Google Play

| Appka | Privacy Policy URL | Support URL | Marketing URL |
|---|---|---|---|
| RallyMix | https://jakubkubesa.github.io/AppsDevelopment/rallymix/privacy.html | https://jakubkubesa.github.io/AppsDevelopment/rallymix/support.html | https://jakubkubesa.github.io/AppsDevelopment/rallymix/ |
| ButtonDeck | https://jakubkubesa.github.io/AppsDevelopment/buttondeck/privacy.html | https://jakubkubesa.github.io/AppsDevelopment/buttondeck/support.html | https://jakubkubesa.github.io/AppsDevelopment/buttondeck/ |
| Beepwise | https://jakubkubesa.github.io/AppsDevelopment/beepwise/privacy.html | https://jakubkubesa.github.io/AppsDevelopment/beepwise/support.html | https://jakubkubesa.github.io/AppsDevelopment/beepwise/ |
| Barometric Pressure Alerts | https://jakubkubesa.github.io/AppsDevelopment/barometer/privacy.html | https://jakubkubesa.github.io/AppsDevelopment/barometer/support.html | https://jakubkubesa.github.io/AppsDevelopment/barometer/ |

Kontaktní e-mail na všech stránkách: `jkubesa.pracovni@gmail.com`.

## Přidání další appky

1. Zkopíruj složku `_template/` jako `nazev-appky/` (malými písmeny, bez mezer; z názvu složky bude adresa).
2. Nahraď zástupné texty: `APP_NAME`, `SHORT_TAGLINE`, `#ACCENT` (barva appky), `ONE_PARAGRAPH_WHAT_THE_APP_DOES`, `FEATURE_…`, `QUESTION_…`, `DATE`, `WHAT_THE_APP_SAVES`.
3. Do `privacy.html` přidej sekci ke každému oprávnění nebo funkci, která pracuje s daty: fotoaparát, poloha, senzory, notifikace, sdílení, export, přihlášení, reklama, analytika. Zásady musí odpovídat tomu, co vyplníš v App Store Connect → App Privacy.
4. Přidej ikonu 192 × 192 px jako `icon-192.png`, například `sips -z 192 192 ikona-1024.png --out nazev-appky/icon-192.png`.
5. Do `index.html` v kořeni zkopíruj jednu kartu `<article class="card app">` a uprav ji.
6. Commit a push. Za 1–2 minuty jsou stránky online.

## Co Apple vyžaduje (a tenhle web splňuje)

- **Privacy Policy URL** u každé appky. Stránka musí být veřejná a popisovat, jaká data appka sbírá, k čemu, jak dlouho je drží a jak požádat o smazání (pravidlo 5.1.1). Hosting na GitHub Pages Applu nevadí a jedno repo pro víc appek také ne, pokud má každá appka svou stránku.
- **Odkaz na zásady i přímo v appce** (pravidlo 5.1.1). RallyMix ho má v Nastavení a na obrazovce Pro, ButtonDeck v Nastavení.
- **Support URL** se skutečným kontaktem (pravidlo 1.5). Proto je e-mail na každé stránce podpory.

## Zapnutí GitHub Pages (jednou)

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, složka **/ (root)** → Save.
