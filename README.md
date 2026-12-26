# Tamil Desktop Keymaps (XML)

Unicode & **TACE-16** Tamil keyboard layout XML files for desktop typing tools and DTP/publishing workflows.

## Included Layouts (v1.3.0)

### 1. Unicode XMLs (Web, Office, Email, General Use)

| File | Rules | Mode | Key Highlights |
| :--- | :---: | :--- | :--- |
| `Tamil_Unicode_Simple.xml` | 913 | Pulli-first (auto-doubling) | Alphabetical 26-key (`q`=க் … `p`=ம், `a`=ய் … `k`=ன்); `l` modifier for vowel length & Sanskrit/Grantha (`ql`=ஸ்ரீ, `wl`=க்ஷ், `el`=ஹ், `rl`=ஷ், `tl`=ஸ், `yl`=ஜ், `ul`=ஶ், `il`=ௐ, `ml`=ஃ); `<consonant> + ml` → `<consonant>ஃ` |
| `Tamil_Unicode_SimpleDT.xml` | 548 | Dot Typing (no auto-doubling) | Bare consonants (`q`=க … `p`=ம); `l` adds pulli (`ql`=க்); `uyir + l` → `uyir + ஃ`; **`qll`..`ill`** for Grantha & ௐ (`yll`=ஜ, `ylll`=ஜ், `yllz`=ஜா); `<consonant> + ml` → `<consonant>ஃ`; `Shift+A..Z` = English caps |
| `Tamil_Unicode_Tamil26.xml` | 571 | Pulli-first | Standard Tamil 26 layout (`s`=க், `q`=ங், `a`=த், `b`=ல், `y`=ஐ …); `g` modifier for vowel length & Grantha (`qg`=ஸ்ரீ … `yg`=ஜ், `ig`=ௐ, `mg`=ஃ); `<consonant> + mg` → `<consonant>ஃ` |
| `Tamil_Unicode_Tamil26DT.xml` | 547 | Dot Typing (no auto-doubling) | Bare consonants (`s`=க, `a`=த, `b`=ல, `y`=ஐ …); `g` adds pulli (`sg`=க்); **`yg`=ஜ (`ygg`=ஜ், `ygh`=ஜா)**; `uyir + g` → `uyir + ஃ`; **`qgg`..`igg`** for Grantha & ௐ; `<consonant> + mg` → `<consonant>ஃ`; `Shift+A..Z` = English caps |

### 2. TACE-16 XMLs (`tace/`, DTP & Publishing)

| File | Rules | Mode |
| :--- | :---: | :--- |
| `tace/Tamil_TACE_Simple.xml` | 913 | Pulli-first (TACE-16 encoded) |
| `tace/Tamil_TACE_SimpleDT.xml` | 548 | Dot Typing (TACE-16 encoded) |
| `tace/Tamil_TACE_Tamil26.xml` | 571 | Pulli-first (TACE-16 encoded) |
| `tace/Tamil_TACE_Tamil26DT.xml` | 547 | Dot Typing (TACE-16 encoded, `yg`=ஜ) |

All TACE-16 layouts share the exact same key rules as their Unicode counterparts (including `Shift+A..Z` pure English caps, `yg → ஜ` in `Tamil26DT`, and `<consonant> + mg/ml → <consonant>ஃ`).

## Uyir + Dot Mapping (`SimpleDT` & `Tamil26DT`)

| Vowel | Tamil26DT (`+ g`) | SimpleDT (`+ l`) | Output | Double Tap (Long Vowel) |
| :--- | :--- | :--- | :---: | :--- |
| அ | `hg` | `zl` | அஃ | `hh` / `zz` → ஆ |
| இ | `jg` | `xl` | இஃ | `jj` / `xx` → ஈ |
| உ | `kg` | `cl` | உஃ | `kk` / `cc` → ஊ |
| எ | `lg` | `vl` | எஃ | `ll` / `vv` → ஏ |
| ஐ | `ymg` (`y`+`mg`) | `bl` | ஐஃ | — |
| ஒ | `ng` | `nl` | ஒஃ | `nn` / `nn` → ஓ |
| ஔ | `mg` | `ml` | ஃ | Standalone aytham |

## Download

- **All 8 XMLs (Unicode + TACE-16 ZIP) & TACE-only ZIP:** Check the [Releases](../../releases/latest) page.
- **Or clone with Git:**
  ```bash
  git clone https://github.com/fullstack-developer-dotnet-csharp-php/tamil-desktop-keymaps.git
  ```

## License

Free and open for personal and community use. Companion desktop keymaps for [Open Tamil Keyboard](https://github.com/fullstack-developer-dotnet-csharp-php/open-keyboard).
