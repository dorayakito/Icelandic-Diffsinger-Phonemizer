# OpenUtau DiffSinger Icelandic Multilingual Phonemizer

Hljóðritari (phonemizer) fyrir íslensku í DiffSinger sem nýtir fjöltyngda raddbanka (t.d. LUNAI, BRAPA, UFR og fleiri) í [OpenUtau](https://github.com/stakira/OpenUtau).

DiffSinger phonemizer for the Icelandic language (Íslenska) designed for multilingual voicebanks (e.g., LUNAI, BRAPA, UFR, and others) in [OpenUtau](https://github.com/stakira/OpenUtau).

---

## Upplýsingar í OpenUtau / OpenUtau Selector Details

- **Heiti / Name**: `DiffSinger Icelandic Multilingual`
- **Kóði / Code**: `DIFFS IS MULTI`
- **Tungumál / Language**: `IS`

---

## Íslenska

### Eiginleikar

- **Heildstætt framburðarorðasafn**: Inniheldur 44.745 orð úr `iceprondict` (stöðluð framburðarafbrigði).
- **Reglukerfi fyrir stafsetningu í hljóðritun (G2P)**: Sjálfvirk beiting á reglum **Hljóðritarans** (eftir Max Naylor) fyrir orðmyndir sem ekki finnast í orðasafninu (t.d. beygingarmyndir eins og `klæðst`, samsett orð og sérnöfn).
- **Bein innsláttur á hljóðtáknum og SAMPA**:
  - Hljóðeindir beint úr raddbanka með tungumálaforskeyti (t.d. `en/th fr/ou`).
  - Íslensk X-SAMPA hljóðritun með forskeytinu `sampa:` (t.d. `sampa: T u:`).
  - Þagnir og andardráttur: `SP`, `R`, `-` (þögn) og `AP`, `br` (öndun).
- **Sjálfvirk textasamræming**: Sjálfvirk meðhöndlun á hástöfum/lágstöfum, sundurgreindum Unicode-stöfum og greinarmerkjum.
- **Ströng hljóðeindaprófun**: Sjálfvirk athugun á því að öll hljóðtákn séu til staðar í raddbankanum.

### Uppsetning

1. Sæktu eða compilaðu skránna (`OpenUtau.Plugin.Icelandic.dll`).
2. Settu DLL-skránna í `Plugins` möppuna í OpenUtau:
   - **macOS**: `~/Library/Application Support/OpenUtau/Plugins/` (eða `~/Library/OpenUtau/Plugins/`)
   - **Windows**: `%AppData%/OpenUtau/Plugins/`
   - **Linux**: `~/.config/OpenUtau/Plugins/`
3. Ræstu OpenUtau, veldu DiffSinger-rás og veldu hljóðritarann **`DiffSinger Icelandic Multilingual`** (`DIFFS IS MULTI`).

### Samantekt úr kóða (Build)

Til að compila með .NET 10 SDK eða nýrra:

```bash
dotnet build OpenUtau.Plugin.Icelandic.csproj -c Release
```

DLL-skráin verður staðsett í `bin/Release/net10.0/OpenUtau.Plugin.Icelandic.dll`.

### Sérstillingar og aðlaganir

Í stillingamöppu raddbankans (t.d. `configs/dsdur/`):

1. **Hljóðvörpun (`icelandic-mapping.json`)**:
   Yfirskrifar vörpun úr SAMPA í hljóðeindir raddbankans:
   ```json
   {
     "Y": ["fr/uh"],
     "r": ["es/r"]
   }
   ```

2. **Sérsniðið orðasafn (`icelandic-words.json`)**:
   Skilgreinir sértækan framburð fyrir stök orð eða nöfn:
   ```json
   {
     "þú": ["en/th", "fr/ou"]
   }
   ```

---

## English

### Features

- **Static Pronunciation Dictionary**: Integrated with 44,745 standard clear pronunciations from `iceprondict`.
- **Grapheme-to-Phoneme Rule Engine**: Automatic fallback using **Hljóðritarinn** phonetic rules (by Max Naylor) for out-of-vocabulary words (e.g., inflected forms like `klæðst`, compound words, and proper nouns).
- **Direct Phonetic / SAMPA Input**:
  - Direct voicebank tokens with language prefix (e.g., `en/th fr/ou`).
  - Icelandic X-SAMPA input with `sampa:` prefix (e.g., `sampa: T u:`).
  - Pauses and rests: `SP`, `R`, `-` (silence/pause) and `AP`, `br` (breath/aspiration).
- **Text Normalization**: Automatic handling of casing, decomposed Unicode characters, and punctuation cleanup.
- **Strict Voicebank Validation**: Automatic token validation against acoustic, duration, and pitch inventories.

### Installation

1. Download or build the plugin assembly (`OpenUtau.Plugin.Icelandic.dll`).
2. Copy the DLL into your OpenUtau `Plugins` directory:
   - **macOS**: `~/Library/Application Support/OpenUtau/Plugins/` (or `~/Library/OpenUtau/Plugins/`)
   - **Windows**: `%AppData%/OpenUtau/Plugins/`
   - **Linux**: `~/.config/OpenUtau/Plugins/`
3. Restart OpenUtau, select your DiffSinger track, and choose **`DiffSinger Icelandic Multilingual`** (`DIFFS IS MULTI`).

### Building from Source

To compile using .NET 10 SDK or later:

```bash
dotnet build OpenUtau.Plugin.Icelandic.csproj -c Release
```

The output DLL is located at `bin/Release/net10.0/OpenUtau.Plugin.Icelandic.dll`.

### Customization and Overrides

Inside your voicebank configuration folder (e.g., `configs/dsdur/`):

1. **Global Phonetic Mapping (`icelandic-mapping.json`)**:
   Override SAMPA to voicebank token mappings:
   ```json
   {
     "Y": ["fr/uh"],
     "r": ["es/r"]
   }
   ```

2. **Custom Word Dictionary (`icelandic-words.json`)**:
   Define custom pronunciations for specific words or proper names:
   ```json
   {
     "þú": ["en/th", "fr/ou"]
   }
   ```

---

## Heimildir og þakkir / Data Sources & Credits

- **iceprondict**: Icelandic Pronunciation Dictionary for Language Technology by Grammatek ehf. (Anna Björk Nikulásdóttir, Bjarki Ármannsson, Bryndís Bergþórsdóttir, Eiríkur Rögnvaldsson) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Hljóðritarinn**: Grapheme-to-phoneme rule system by Max Naylor.
- **Íslensk hljóðkerfisfræði (IPV)**: Eiríkur Rögnvaldsson.

---

## Leyfi / License

Released under the MIT License. Pronunciation dictionary data remains under CC BY 4.0.
