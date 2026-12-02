<p>
  <a href="https://www.wuppertal.de"><picture><source media="(prefers-color-scheme: dark)" srcset="https://digital-twin-wuppertal-live.github.io/wuppertal-signet-light.svg"><img alt="Stadt Wuppertal" height="30" src="https://digital-twin-wuppertal-live.github.io/wuppertal-signet-dark.svg"></picture></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://cismet.de"><picture><source media="(prefers-color-scheme: dark)" srcset="https://digital-twin-wuppertal-live.github.io/cismet-wordmark-dark.svg"><img alt="cismet" height="30" src="https://digital-twin-wuppertal-live.github.io/cismet-wordmark-light.svg"></picture></a>
</p>

### Urbaner Digitaler Zwilling Wuppertal ("DigiTal Zwilling") ###

Die Stadt Wuppertal baut unter der Projektbezeichnung **DigiTal Zwilling** seit dem Jahr 2023 einen Urbanen Digitalen Zwilling auf. Hierbei handelt es sich um eines der drei großen Umsetzungsprojekte aus der bis Ende 2026 laufenden Phase B des Wuppertaler Smart-City-Projekts [smart.wuppertal](https://smart.wuppertal.de/strategie/strategieprozess.php). Das Projekt wird im Rahmen der dritten Session des Förderprogramms Smart Cities made in Germany vom Bundesministerium für Wohnen, Stadtentwicklung und Bauwesen gefördert. Als Projektträger fungiert die Kreditanstalt für Wiederaufbau KfW.

Der DigiTal Zwilling ist ein „System of Systems“. Insbesondere umfasst er eine Reihe an Web-Applikationen, die den DigiTal Zwilling für die Nutzerinnen und Nutzer erschließen. Diese Applikationen werden hier unter der github-Organisationsbezeichnung „digital-twin-wuppertal-live“ projektbegleitend, also beginnend mit lauffähigen Prototypen, publiziert. Das Flaggschiff dieser Applikationen wird eine generische Anwendung sein, in der man sich seine Arbeitsumgebung aus allen Daten, Diensten und Funktionen des DigiTal Zwillings frei zusammenstellen kann. Darüber hinaus werden wir einige Anwendungen für breitere Themenkomplexe (**Fachzwillinge**) und eine Vielzahl themenspezifischer Applikationen (**Teilzwillinge**) bereitstellen. Mit den Teilzwillingen bedienen wir konkrete und wiederkehrende Informationsbedarfe. So können die Nutzerinnen und Nutzer z. B. mit dem Teilzwilling „Starkregengefahrenkarte“ die Gefährdung ihrer Grundstücke durch mögliche Starkregenereignisse untersuchen.

Die seit 2016 von der Stadt Wuppertal entwickelten modernen Web-Kartenanwendungen **TopicMaps Wuppertal** werden wir sukzessive zu Teilzwillingen und damit zu Anwendungskomponenten des Digital Zwillings qualifizieren.

#### Die Anwendungen

Jede Anwendung hat in dieser Organisation ein eigenes Repository und läuft über GitHub Pages. Gebaut werden sie aus [cismet/carma](https://github.com/cismet/carma), den Quellcode der veröffentlichten Fassungen enthält zusätzlich [sourcecode-mirror](https://github.com/digital-twin-wuppertal-live/sourcecode-mirror). Die Tabelle wird nach jeder Veröffentlichung neu geschrieben.

**[Übersicht mit Suche, QR-Codes und den letzten Veröffentlichungen](https://digital-twin-wuppertal-live.github.io/)**

##### Geoportal

| Anwendung | Version | Online seit | carma-Commit |
|---|---|---|---|
| [Geoportal Wuppertal](https://digital-twin-wuppertal-live.github.io/geoportal/) | 1.3.14 | 25.11.2026 | [`4dc3f98`](https://github.com/cismet/carma/commit/4dc3f986d111af01e4ea528bdc7199f512c7e55f) show vector style links |

##### Themenkarten und Teilzwillinge

| Anwendung | Version | Online seit | carma-Commit |
|---|---|---|---|
| [B-Plan-Auskunft Wuppertal](https://digital-twin-wuppertal-live.github.io/bplan-auskunft/) | 2.3.11 | 07.07.2026 | [`f093182`](https://github.com/cismet/carma/commit/f093182440b900c9c296024489e8267f4fd3ab0f) update infobox headers |
| [Bäderkarte Wuppertal](https://digital-twin-wuppertal-live.github.io/baederkarte/) | 2.0.7 | 31.10.2025 | [`160b842`](https://github.com/cismet/carma/commit/160b8424bb8bccc8acf940bb537699ec7e67f857) Update version.json based on patch |
| [E-Auto-Ladestationskarte Wuppertal](https://digital-twin-wuppertal-live.github.io/elektromobilitaet/) | 2.1.6 | 17.11.2025 | [`cb13e69`](https://github.com/cismet/carma/commit/cb13e69252cdb9600a7c4b8e9de94aaa472be9bf) Update version.json based on patch |
| [E-Fahrrad-Karte Wuppertal](https://digital-twin-wuppertal-live.github.io/ebikes/) | 2.1.6 | 17.11.2025 | [`5071374`](https://github.com/cismet/carma/commit/5071374df4b663d0060ae79d4ff28dad64c1bbf2) Update version.json based on patch |
| [FNP-Inspektor Wuppertal](https://digital-twin-wuppertal-live.github.io/fnp-inspektor/) | 2.3.11 | 17.06.2026 | [`50fa83f`](https://github.com/cismet/carma/commit/50fa83fdbb0bc646f82a034e8a316729e17defc6) fix(fnp-inspektor): tolerate missing document m… |
| [Generic Topicmap](https://digital-twin-wuppertal-live.github.io/generic-topicmap/) | 2.4.2 | 07.04.2026 | [`66464ee`](https://github.com/cismet/carma/commit/66464ee1a63b5ac97115e229f4f7827a22869f0a) Update version.json based on patch |
| [Hitze in Wuppertal](https://digital-twin-wuppertal-live.github.io/hitzeinderstadt/) | 2.0.5 | 31.10.2025 | [`271264b`](https://github.com/cismet/carma/commit/271264b709790d9549ef3fca44ef718497f93d80) Update version.json based on patch |
| [Hochwassergefahrenkarte Wuppertal](https://digital-twin-wuppertal-live.github.io/floodingmap/) | 3.0.5 | 12.05.2026 | [`d568822`](https://github.com/cismet/carma/commit/d568822bcbca59e6c9ca507c6023e7275b948366) Update version.json based on patch |
| [Kita-Finder Wuppertal](https://digital-twin-wuppertal-live.github.io/kita-finder/) | 2.0.8 | 11.05.2026 | [`2b1c1c7`](https://github.com/cismet/carma/commit/2b1c1c727d03a8638f3669feb3c927ed0a021d35) #645 hide temporary remove all drafts button |
| [Klimaortkarte Wuppertal](https://digital-twin-wuppertal-live.github.io/klimaorte/) | 2.1.7 | 17.11.2025 | [`0d3061c`](https://github.com/cismet/carma/commit/0d3061c4baae1439c060296d94762f31a2e0276c) Update version.json based on patch |
| [Kulturstadtplan Wuppertal](https://digital-twin-wuppertal-live.github.io/kulturstadtplan/) | 2.0.7 | 31.10.2025 | [`f819554`](https://github.com/cismet/carma/commit/f81955473671a2cca0059ed5de11b1c3fd6c7f7c) Update version.json based on patch |
| [Leerstandsmanagement Wuppertal](https://digital-twin-wuppertal-live.github.io/tz-leerstandsmanagement/) | 0.2.0 | 29.09.2026 | [`396dbd6`](https://github.com/cismet/carma/commit/396dbd6248c925aa6d7fd8549949537951c420c1) feat(tz-leerstandsmanagement): frame non-live d… |
| [Luftmessstationskarte Wuppertal](https://digital-twin-wuppertal-live.github.io/luftmessstationen/) | 1.1.8 | 17.11.2025 | [`d96d3a3`](https://github.com/cismet/carma/commit/d96d3a3987732ac317a0e2b17b9ea34e40a23dda) Update version.json based on patch |
| [Online-Stadtplan Wuppertal](https://digital-twin-wuppertal-live.github.io/stadtplan/) | 3.0.3 | 16.11.2026 | [`b6e4154`](https://github.com/cismet/carma/commit/b6e41544fd5b274a6aea5ae6d41e67bb14c4cebd) Update version.json based on patch |
| [Park+Ride-Karte Wuppertal](https://digital-twin-wuppertal-live.github.io/xandride/) | 2.0.7 | 17.11.2025 | [`9d7890a`](https://github.com/cismet/carma/commit/9d7890a69973018856a4a80e054a105864645b32) Update version.json based on patch |
| [Potenzialflächen-Online Wuppertal](https://digital-twin-wuppertal-live.github.io/potenzialflaechen-online/) | 1.3.8 | 12.05.2026 | [`b76ba82`](https://github.com/cismet/carma/commit/b76ba82b36e2fcf157a26c83b18f744a45332ed0) Update version.json based on patch |
| [Starkregengefahrenkarte Wuppertal](https://digital-twin-wuppertal-live.github.io/rainhazardmap/) | 3.6.4 | 31.10.2025 | [`8f20a97`](https://github.com/cismet/carma/commit/8f20a972a26085d0c5138df7d6b6ac637b176819) Update version.json based on patch |
| [Teilzwilling Baumbewirtschaftung Wuppertal](https://digital-twin-wuppertal-live.github.io/tz-baumbewirtschaftung/) | 0.8.1 | 30.10.2026 | [`d230ac5`](https://github.com/cismet/carma/commit/d230ac58637accfc00e6dbe22e340308e72f7c30) fix(utils): avoid double slash in DAQ request U… |
| [Umweltalarm Wuppertal](https://digital-twin-wuppertal-live.github.io/umweltalarm/) | 1.3.5 | 12.05.2026 | [`7ad1a60`](https://github.com/cismet/carma/commit/7ad1a60aa8da7443c550d5c80a5ee443f940cc14) update secondary info footer |
| [Vorhabenkarte Wuppertal](https://digital-twin-wuppertal-live.github.io/vorhabenkarte/) | 1.1.0 | 02.12.2026 | [`1c04a76`](https://github.com/cismet/carma/commit/1c04a76e2508f20d0d260c413ab7615fc178b363) ci: keep the PR preview overview on the org hom… |

##### Fachanwendungen der Verwaltung

| Anwendung | Version | Online seit | carma-Commit |
|---|---|---|---|
| [BelIS Desktop](https://digital-twin-wuppertal-live.github.io/belis-desktop/) | 0.10.2 | 15.10.2026 | [`bccee54`](https://github.com/cismet/carma/commit/bccee543a2724875159eb699b07c74cb1c8112aa) add option for marker from url |
| [LagIS Desktop](https://digital-twin-wuppertal-live.github.io/lagis-desktop/) | 1.11.1 | 02.12.2026 | [`a01e295`](https://github.com/cismet/carma/commit/a01e295ff98f034d0d35d762c489f3c280ce8b6d) #877 use live verdis api in lagis |
| [VerDIS Desktop](https://digital-twin-wuppertal-live.github.io/verdis-desktop/) | 1.5.0 | 21.04.2026 | [`ce840eb`](https://github.com/cismet/carma/commit/ce840ebf23c836d7fdc2c56ed5361c2f4c64c599) update verdis-dektop live deployment |

##### Rechtliches

| Anwendung | Version | Online seit | carma-Commit |
|---|---|---|---|
| [Impressum und Datenschutz](https://digital-twin-wuppertal-live.github.io/legals/) |  | 04.11.2025 | [`0e219bb`](https://github.com/cismet/carma/commit/0e219bb55d52711dfddc3ca3ca68962410ba37c9) hide collapsible button in infobox when on mobi… |

<details>
<summary>Weitere Repositories</summary>

- [buga-haengebruecke-web-vr-app](https://github.com/digital-twin-wuppertal-live/buga-haengebruecke-web-vr-app): Digital Twin — Hängebrücke Wuppertal Interactive 3D Model of the Wuppertal Suspension Bridge ([Seite](https://digital-twin-wuppertal-live.github.io/buga-haengebruecke-web-vr-app/))
- [deployment_template](https://github.com/digital-twin-wuppertal-live/deployment_template): Use this template to create new deployment projects ([Seite](https://digital-twin-wuppertal-live.github.io/deployment_template/))
- `ehrenamtskarte`: in carma für die Veröffentlichung eingerichtet, das Repository gibt es noch nicht

</details>

#### Wer diese Organisation betreut

Die Stadt Wuppertal und die cismet GmbH verwalten diese Organisation gemeinsam. Die Stadt baut den DigiTal Zwilling auf, cismet entwickelt die Anwendungen in [cismet/carma](https://github.com/cismet/carma) und veröffentlicht sie hier.
