# CLAUDE.md – aahq.fi

Ohjeet Claudelle (ja muille) tämän repon kanssa työskentelyyn.

## Mikä tämä on

`aahq.fi` on Aki Angervuon henkilökohtainen "Personal OS": minimalistinen, tekninen ja small web -henkinen hubi.
Sivusto **ei ole** blogi, CV eikä työnhakuportfolio. Se kokoaa yhteen: mitä teen nyt, projektit, valokuvat,
lyhyen esittelyn, linkit ja myöhemmin oman infran tilatiedot.

## Periaatteet (älä riko näitä ilman Akin lupaa)

1. Ei blogia, ei CV-sivua, ei täytesisältöä.
2. Ei tietokantaa eikä backendia ensimmäisessä versiossa.
3. **Sivuston pitää toimia täysin ilman JavaScriptiä.** JS on vain progressiivista lisäystä (kello, status, pienet efektit).
4. Mobiili ensin, nopea, kevyt, saavutettava.
5. Sisältö (Markdown/data) ja ulkoasu (templatet/CSS) pidetään erillään.
6. Tavallinen moderni CSS. Ei Tailwindia, ei UI-kirjastoja. Visuaalinen identiteetti on oma.
7. Kaikki lähdekoodi ja sisältö Gitissä. RAW-kuvia ei koskaan repoon.
8. Siirrettävyys: tuotos on staattista HTML:ää, joka toimii missä tahansa; vältä Cloudflare-lukkiutumista.
9. Ylläpito mahdollisimman kevyt: vähän riippuvuuksia, ei npm:ää ellei ole pakko.
10. Mieluummin kolmannen osapuolen pyynnöt pois (fontit ja ikonit itse hostattuna / inline-SVG).

## Tekniikka

- **Hugo** (extended), versio lukittu `build.sh`:ssa (`HUGO_VERSION`). Teema vaatii vähintään 0.160.
- Teema: `themes/rewired` (git-submoduuli). Muutokset tehdään ylikirjoittamalla projektin `layouts/`- ja
  `assets/`-kansioissa, **ei koskaan muokata submoduulia suoraan**.
- Konfiguraatio: `hugo.toml`. Sisältö: `content/en/` (kieli: englanti, `defaultContentLanguageInSubdir = false`).
- Deploy: Cloudflare Workers static assets (`wrangler.jsonc`, tuotos `./public`, build `build.sh`).

## Komennot

```sh
git submodule update --init --recursive   # teema
hugo server -D                            # kehityspalvelin luonnoksineen
hugo build --gc --minify                  # tuotantobuild -> public/
```

## Haarat ja julkaisu

- `preview` = oletushaara, kehitys tapahtuu täällä.
- `production` = live aahq.fi. Päivitetään vain Akin päätöksellä.
- Claude työskentelee omassa haarassa ja avaa PR:n `preview`-haaraan. Ei pushia `production`-haaraan.
- **Älä ota käyttöön, julkaise tai muuta Cloudflare-asetuksia ilman Akin erillistä lupaa.**

## Sivurakenne

```
/            Home – Personal OS -dashboard (nimi, tagline, Now-tiivistelmä, projektit, kuvat, linkit)
/now         Yksi sivu: Currently building / Exploring / Planning / Recently + "Last updated". Ei aikajanaa.
/projects    Projektit dokumentaationa (homelab, personal-cloud, ...)
/photos      Valikoidut kuvat (avoin: oma galleria vai ulkoinen a85.1g.fi)
/about       Lyhyt esittely
/links       Profiilit ja palvelut
/status      Myöhemmin
```

## Sisältökäytännöt

- Projekti = page bundle: `content/en/projects/<slug>/index.md` (+ kuvat samassa kansiossa).
  Front matter: `title`, `description`, `status` (active | paused | completed), `tags`, `projectUrl`, `date`.
- Now-sisältö yhdessä tiedostossa (`content/en/now.md` tai `data/now.toml`), päivitä `lastmod`.
- Ei teeman esimerkkisisältöä tuotannossa. Tarkista, ettei turhia taksonomiasivuja synny.
- Luonnokset `draft = true`. Tarkista ennen julkaisua, ettei valikko linkitä luonnoksiin.
- Teksti englanniksi, ellei toisin sovita.

## Kuvat

- Lähdekuvat page bundleihin kohtuullisessa koossa (esim. pitkä sivu ≤ 3000 px, JPEG). Ei RAW-kuvia.
- Hugo Pipes tuottaa build-aikana WebP-versiot ja `srcset`-koot (`.Resize`/`.Process "webp"`), `<picture>`, `loading="lazy"`,
  `width`/`height` aina mukana, `alt` pakollinen.
- AVIF: tarkista Hugon tuki; tarvittaessa esikäsittely erillisellä skriptillä.
- Jos kuvamäärä kasvaa suureksi, siirretään object storageen (päätös Akilla).

## /status (myöhemmin)

1. vaihe: staattinen `data/status.toml` -> partial.
2. vaihe: build-aikainen haku (`resources.GetRemote`) + ajastettu rebuild, tai pieni Worker-API + valinnainen JS.
Sivun pitää näyttää järkevä sisältö myös ilman JS:ää ja jos API on alhaalla.

## Laatu ennen PR:ää

- `hugo build` ilman virheitä tai varoituksia.
- Sivut toimivat JS pois päältä.
- Ei rikkinäisiä sisäisiä linkkejä, 404-sivu olemassa.
- Meta description + Open Graph jokaisella sivulla.
- Mobiilinäkymä tarkistettu.

## Työskentelytapa

- Aki kirjoittaa suomeksi: vastaa suomeksi.
- Älä aloita isoja muutoksia, asenna mitään tai julkaise ilman Akin "go"-lupaa.
- Ehdota ensin, toteuta sitten pienissä, katselmoitavissa PR:issä.

## Avoimet päätökset

- Rewired-teema vai oma ulkoasu?
- Photos: oma galleria vai ulkoinen a85.1g.fi?
- Pelkkä englanti vai myös suomi?
- lab.aahq.fi:n rooli etusivulla.
- Statusdatan lähde (esim. Uptime Kuma).
