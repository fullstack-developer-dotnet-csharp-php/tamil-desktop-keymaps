# Tamil Desktop Keymaps (XML)

Unicode Tamil keyboard layout XML files for desktop typing tools.

## Included Layouts (v1.2.0)

| File | Rules | Mode | Key Highlights |
| :--- | :---: | :--- | :--- |
| `Tamil_Unicode_Simple.xml` | 913 | Pulli-first (auto-doubling) | Alphabetical 26-key (`q`=க் … `p`=ம், `a`=ய் … `k`=ன்); `l` modifier for vowel length & Sanskrit/Grantha (`ql`=ஸ்ரீ, `wl`=க்ஷ், `el`=ஹ், `rl`=ஷ், `tl`=ஸ், `yl`=ஜ், `ul`=ஶ், `il`=ௐ, `ml`=ஃ); `<consonant> + ml` → `<consonant>ஃ` (e.g. `uml`=தஃ, `qml`=கஃ) |
| `Tamil_Unicode_SimpleDT.xml` | 548 | Dot Typing (no auto-doubling) | Bare consonants (`q`=க … `p`=ம); `l` adds pulli (`ql`=க்); `uyir + l` → `uyir + ஃ`; **`qll`..`ill`** for Grantha & ௐ (`yll`=ஜ, `ylll`=ஜ், `yllz`=ஜா); `<consonant> + ml` → `<consonant>ஃ` (e.g. `uml`=தஃ, `qml`=கஃ); `Shift+A..Z` = English caps |
| `Tamil_Unicode_Tamil26.xml` | 571 | Pulli-first | Standard Tamil 26 layout (`s`=க், `q`=ங், `a`=த், `b`=ல், `y`=ஐ …); `g` modifier for vowel length & Grantha (`qg`=ஸ்ரீ, `wg`=க்ஷ், `eg`=ஹ், `rg`=ஷ், `tg`=ஸ், `yg`=ஜ், `ug`=ஶ், `ig`=ௐ, `mg`=ஃ); `<consonant> + mg` → `<consonant>ஃ` (e.g. `amg`=தஃ, `rmg`=பஃ) |
| `Tamil_Unicode_Tamil26DT.xml` | 547 | Dot Typing (no auto-doubling) | Bare consonants (`s`=க, `a`=த, `b`=ல, `y`=ஐ …); `g` adds pulli (`sg`=க்); **`yg`=ஜ (`ygg`=ஜ், `ygh`=ஜா)**; `uyir + g` → `uyir + ஃ`; **`qgg`..`igg`** for Grantha & ௐ; `<consonant> + mg` → `<consonant>ஃ` (e.g. `amg`=தஃ, `rmg`=பஃ); `Shift+A..Z` = English caps |

## What's New in v1.2.0

- **`Tamil26DT` `yg` → `ஜ`** (`ygg` → `ஜ்`, `ygh` → `ஜா` … `ygm` → `ஜௌ`), keeping `b` = `ல` and `y` = `ஐ` across both Tamil 26 layouts (`Simple` / `SimpleDT` keep `d` = `ல`/`ல்`, `b` = `ஐ`).
- **`<consonant> + mg` / `<consonant> + ml` → `<consonant>ஃ`** across all 4 layouts (all 18 Tamil consonants, e.g., `rmg` → `பஃ` for `பஃறுளி`, `amg` → `தஃ`, `uml` → `தஃ`, `qml` → `கஃ`).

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

## Sanskrit / Grantha via Double-Dot (`SimpleDT` & `Tamil26DT`)

All 26 `Shift + A..Z` keys remain **pure English uppercase letters** (`A`–`Z`).

| Tamil26DT | SimpleDT | Output | Example with dot/vowel |
| :--- | :--- | :---: | :--- |
| `qgg` | `qll` | ஸ்ரீ | — |
| `wgg` | `wll` | க்ஷ | `wggg` / `wlll` = க்ஷ், `wggh` / `wllz` = க்ஷா |
| `egg` | `ell` | ஹ | `eggg` / `elll` = ஹ், `eggh` / `ellz` = ஹா |
| `rgg` | `rll` | ஷ | `rggg` / `rlll` = ஷ், `rggh` / `rllz` = ஷா |
| `tgg` | `tll` | ஸ | `tggg` / `tlll` = ஸ், `tggh` / `tllz` = ஸா |
| `yg` (also `ygg`=ஜ்) | `yll` | ஜ | `ygg` / `ylll` = ஜ், `ygh` / `yllz` = ஜா |
| `ugg` | `ull` | ஶ | `uggg` / `ulll` = ஶ், `uggh` / `ullz` = ஶா |
| `igg` | `ill` | ௐ | — |

Lowercase English escapes work with `` a` ``–`` z` `` across all 4 layouts.

## Download

- **All 4 XMLs (ZIP):** Check the [Releases](../../releases/latest) page.
- **Or clone with Git:**
  ```bash
  git clone https://github.com/fullstack-developer-dotnet-csharp-php/tamil-desktop-keymaps.git
  ```

## License

Free and open for personal and community use. Companion desktop keymaps for [Open Tamil Keyboard](https://github.com/fullstack-developer-dotnet-csharp-php/open-keyboard).
