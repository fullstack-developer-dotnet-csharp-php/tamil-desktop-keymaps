# Tamil Desktop Keymaps (XML)

Unicode Tamil keyboard layout XML files for desktop typing tools.

## Included Layouts

| File | Rules | Mode | Key Highlights |
| :--- | :---: | :--- | :--- |
| `Tamil_Unicode_Simple.xml` | 871 | Pulli-first (auto-doubling) | Alphabetical 26-key (`q`=க் … `p`=ம், `a`=ய் … `k`=ன்); `l` modifier for vowel length & Sanskrit/Grantha (`ql`=ஸ்ரீ, `wl`=க்ஷ், `el`=ஹ், `rl`=ஷ், `tl`=ஸ், `yl`=ஜ், `ul`=ஶ், `il`=ௐ, `ml`=ஃ) |
| `Tamil_Unicode_SimpleDT.xml` | 524 | Dot Typing (no auto-doubling) | Bare consonants (`q`=க … `p`=ம); `l` adds pulli (`ql`=க்); `uyir + l` → `uyir + ஃ`; `Shift+Q..I` for Grantha & ௐ |
| `Tamil_Unicode_Tamil26.xml` | 547 | Pulli-first | Standard Tamil 26 layout (`s`=க், `q`=ங், `a`=த் …); `g` modifier for vowel length & Grantha (`qg`=ஸ்ரீ … `ig`=ௐ, `mg`=ஃ) |
| `Tamil_Unicode_Tamil26DT.xml` | 524 | Dot Typing (no auto-doubling) | Bare consonants (`s`=க, `a`=த …); `g` adds pulli (`sg`=க்); `uyir + g` → `uyir + ஃ`; `Shift+Q..I` for Grantha & ௐ |

## Uyir + Dot Mapping (`SimpleDT` & `Tamil26DT`)

| Vowel | Tamil26DT (`+ g`) | SimpleDT (`+ l`) | Output | Double Tap (Long Vowel) |
| :--- | :--- | :--- | :---: | :--- |
| அ | `hg` | `zl` | அஃ | `hh` / `zz` → ஆ |
| இ | `jg` | `xl` | இஃ | `jj` / `xx` → ஈ |
| உ | `kg` | `cl` | உஃ | `kk` / `cc` → ஊ |
| எ | `lg` | `vl` | எஃ | `ll` / `vv` → ஏ |
| ஐ | `yg` | `bl` | ஐஃ | — |
| ஒ | `ng` | `nl` | ஒஃ | `nn` / `nn` → ஓ |
| ஔ | `mg` | `ml` | ஃ | Standalone aytham |

## Sanskrit / Grantha on `Shift` (`SimpleDT` & `Tamil26DT`)

| Shortcut | Output |
| :--- | :---: |
| `Shift + Q` | ஸ்ரீ |
| `Shift + W` | க்ஷ |
| `Shift + E` | ஹ |
| `Shift + R` | ஷ |
| `Shift + T` | ஸ |
| `Shift + Y` | ஜ |
| `Shift + U` | ஶ |
| `Shift + I` | ௐ |

To type capital English `Q, W, E, R, T, Y, U, I` in DT modes, press the key followed by backtick `` ` `` (e.g. `` Q` `` → `Q`). Lowercase English escapes work with `` a` ``–`` z` `` across all 4 layouts.

## Download

- **All 4 XMLs (ZIP):** Check the [Releases](../../releases/latest) page.
- **Or clone with Git:**
  ```bash
  git clone https://github.com/fullstack-developer-dotnet-csharp-php/tamil-desktop-keymaps.git
  ```

## License

Free and open for personal and community use. Companion desktop keymaps for [Open Tamil Keyboard](https://github.com/fullstack-developer-dotnet-csharp-php/open-keyboard).
