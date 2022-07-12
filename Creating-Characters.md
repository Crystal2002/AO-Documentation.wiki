[This is an Incomplete Page, please be patient!]

Welcome, to the most convoluted part of this program - Creating characters. Don't worry, we're not here to scare you off, but to try and alleviate as much of the pain as possible. We've all been there, it's time to pass on the torch and get the padding between you and the wall out.

## Recommended Tools

It's dangerous to go alone, take some tools to help you along the way!

### Image Editors
There's several different image editors you could use, but amongst some of the most commonly-used ones are these.
* GIMP
* Paint.NET
* Adobe Photoshop [Paid]

### Batch Programs
Helps to cut some of the gruel are these programs.
* Python3
* XnConvert

# General Knowledge

## Accepted Image Formats
For sprites, there are 4 major formats that the client accepts, and will attempt to search for them in top-down order of:
* WebP (`.webp`)
* APNG (`.apng`)
* GIF (`*.gif`)
* PNG (`*.png`)

Please note, that as of current the client does ***NOT*** accept anything other than PNG for `char_icon.png` and for buttons within the `emotions\` folder.

## Content Size

### Sprite Size
By default, the AO Client uses a viewport size of `256x192` (NDS resolution), however many servers will recommend that you create your content in a higher resolution. Generally, it's recommended that you create your content with a 16:9 aspect ratio in mind, as recent client versions (2.8.x onwards) will automatically resize and crop the sprite if it's too large for the viewport. If you're worried about backwards compatibility with clients pre-2.8.x, then you will want to work with a 4:3 aspect ratio.
### Button Size
By default, the size of these buttons should be `40x40` in resolution. However, as of AO 2.9.x, any 1:1 ratio button will be resized. As of AO 2.10, these buttons will follow the scaling setting set in `char.ini`.
### Character Icon Size
By default, the size of this icon should be `60x60`, although if it is higher resolution, it will scale down.

## Folder Structure
Below is the example of a character's folder, located in either `base\characters\` or `base\characters\[SeriesName]\`.

```
[CharacterName]\
   emotions\
      button1_off.png
      button2_off.png
   custom_objections\
      custom.gif
      custom.wav
      custom2.gif
      custom2.wav
   Sprite.png
   Sprite2.png
   char.ini
   char_icon.png
   holdit.wav
   holdit_bubble.gif
   iniswaps.ini
   objection.wav
   objection_bubble.gif
   soundlist.ini
   takethat.wav
   takethat_bubble.gif
```
### Optional Files/Folders
* `\a\` folder
  * This serves as an alternative to `(a)` prefixes on animated sprites
* `\b\` folder
  * This serves as an alternative to `(b)` prefixes on animated sprites
* `holdit`/`objection`/`takethat` WAV & `_bubble` files
  * If your character doesn't use these, don't fret, because these files are pulled from the current theme if they are absent.
* `iniswaps.ini`
  * Introduced in 2.8, this appends additional characters into the INIswaps Dropdown. Can be particularly useful for moving between different versions of the same character, including outfits.
* `soundlist.ini`
  * This file extends the list of options for your SFX Dropdown, which is intended to be used to include character-specific SFX (such as voicelines).
