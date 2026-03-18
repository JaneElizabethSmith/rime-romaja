# rime-romaja   
   
## Description   
**rime-romaja** is a keyboard scheme that enables typing Korean using romanized input. Its name is a blend of *romanized* and *hanja (漢字)*, forming **romaja**.   
   
## Installation   
- Install RIME by performing the installation steps in the [following guide](https://www.mintimate.cc/en/guide/installRime.html)   
- Copy all `.yaml` files of this repository in your RIME config folder   
    - **Linux**: `~/.local/share/fcitx5/rime/`    
    - **Windows**: `C:\Users\<username>\AppData\Roaming\Rime`    
    - **MacOS**: `~/Library/Rime/`    
    - **Android**: `~/Android/data/org.fcitx.fcitx5.android/files/data/rime/`    
- In the config folder, create a `default.custom.yaml` and define the following entry   
    ```
    # default.custom.yaml
    patch:
      config_version: '2024-02-05'
      schema_list:
        - schema: romaja
    
    ```
- Deploy the scheme via the RIME application menu   
- The scheme is now available as RIME input   
   
   
## Typing   
   
### Initial Consonants 【초성】   
| Hangul | Single Letter |   ㄱ |   ㄲ |   ㅋ |   ㄷ |   ㄸ |   ㅌ |   ㅂ |   ㅃ |   ㅍ |   ㅈ |     ㅉ |   ㅊ |   ㅅ |   ㅆ |   ㅎ |   ㄴ |   ㅁ |                     ㅇ |   ㄹ |
|:-------|:--------------|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:------|:----|:----|:----|:----|:----|:----|:----------------------|:----|
| Romaja | x + Consonant |   g | G/K |   k |   d | D/T |   t |   b | B/P |   p | j/z | J/Z/C |   c |   s |   s |   h |   n |   m |     f/q or Shift + 중성 | r/l |

### Vowels 【중성】   
| Hangul | Single Letter |   ㅏ |   ㅓ |   ㅗ |   ㅜ |   ㅡ |   ㅣ |   ㅐ |   ㅔ |   ㅚ |   ㅟ |   ㅑ |   ㅕ |   ㅛ |   ㅠ |   ㅒ |   ㅖ |   ㅘ |   ㅙ |   ㅝ |   ㅞ |   ㅢ |   ー |
|:-------|:--------------|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
| Romaja |     x + Vowel |   a |  eo |   o |   u |  eu |   i |  ae |   e |  oe |  wi |  ya | yeo |  yo |  yu | yae |  ye |  wa | wae |  wo |  we |  ui |   v |

### Final Consonants 【종성】   
| Hangul | Single Letter |   ㄱ |     ㄲ |   ㄳ |   ㄴ |   ㄵ |   ㄶ |   ㄷ |   ㄹ |   ㄺ |   ㄻ |   ㄼ |   ㄽ |   ㄾ |   ㄿ |   ㅀ |   ㅁ |   ㅂ |   ㅄ |   ㅅ |   ㅆ |   ㅇ |   ㅈ |   ㅊ |   ㅋ |   ㅌ |   ㅍ |   ㅎ |
|:-------|:--------------|:----|:------|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
| Romaja | x + Consonant |   g | gg/kk |  gs |   n |  nj |  nh |   d |   r |  rg |  rm |  rb |  rs |  rt |  rp |  rh |   m |   b |  bs |   s |  ss |  ng |   j |   c |   k |   t |   p |   h |

   
### Conversion   
- Press `Enter` to output Hangul   
- Press `Shift + Enter` to output the romanized input   
- Press `Space` to output the first-highlighted suggestion   
- Press `0 … 9` to output a suggestion   
