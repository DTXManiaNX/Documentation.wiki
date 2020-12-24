Music boxes are used within DTXMania to define a collection of songs that are displayed within song select as a sub-folder.
These are generally useful for organizing a large songs folder in ways such as categorizing songs.

To create a music box, you can do one of the following:
 - Prefix the name of the directory containing the songs to put within the music box with `DTXFiles.`:
    - This creates a music box with a title which is the part of the directory's name after the `DTXFiles.` prefix.
```
 - Songs/
    - DTXFiles.Box 1/
       - Song 1/
       - Song 2/
       - ...
    - DTXFiles.Box 2/
       - Song 1/
       - Song 2/
       - ...
    - DTXFiles.Box 3/
       - Song 1/
       - Song 2/
       - ...
```

 - Create a `box.def` [music box definition](#music-box-definition) file within the directory containing the songs to put within the music box:
```
 - Songs/
    - Box 1/
       - box.def
       - Song 1/
       - Song 2/
       - ...
    - Box 2/
       - box.def
       - Song 1/
       - Song 2/
       - ...
    - Box 3/
       - box.def
       - Song 1/
       - Song 2/
       - ...
```

Note that directories on their own are only used to organize the filesystem, if a music box is not defined then their songs appear at the root of song select in-game.

## Music Box Definition

Music box definition is a plaintext, Shift JIS-encoded file format used to define metadata for a music box.
Each line within a music box definition assigns a value to a [key](#keys):
```
#[KEY] [VALUE]
```
If any line is invalid, key is not found, or value is invalid then it is ignored.

### Keys

Note that DTXmaniaNX branches out from the [original DTXMania format](https://osdn.net/projects/dtxmania/wiki/box.def%20format), so new keys will not function on other branches.

| Key | Value Type | Description |
| --- | --- | --- |
| `TITLE` | `Text` | Title of the music box (required) |
| `ARTIST` | `Text` | Name of the artist of the music box |
| `COMMENT` | `Text` | Comments on the music box |
| `GENRE` | `Text` | Name of the genre of the music box |
| `PREVIEW` | `Path` | Audio file to play as a preview when the music box is selected |
| `PREIMAGE` | `Path` | Image file which is the music box's cover |
| `PREMOVIE` | `Path` | Video file to play when the music box is selected |
| `SKINPATH` | `Path` | Skin to use when the music box is selected |
| `FONTCOLOR` | `Hex RGB` | Colour of the music box's title |
| `PERFECTRANGE` | `Hit Range` | Hit range for the perfect judgement of all chips |
| `GREATRANGE` | `Hit Range` | Hit range for the great judgement of all chips |
| `GOODRANGE` | `Hit Range` | Hit range for the good judgement of all chips |
| `POORRANGE` | `Hit Range` | Hit range for the poor judgement of all chips |
| `DRUMPERFECTRANGE` | `Hit Range` | Hit range for the perfect judgement of non-pedal drum chips |
| `DRUMGREATRANGE` | `Hit Range` | Hit range for the great judgement of non-pedal drum chips |
| `DRUMGOODRANGE` | `Hit Range` | Hit range for the good judgement of non-pedal drum chips |
| `DRUMPOORRANGE` | `Hit Range` | Hit range for the poor judgement of non-pedal drum chips |
| `DRUMPEDALPERFECTRANGE` | `Hit Range` | Hit range for the perfect judgement of drum pedal chips |
| `DRUMPEDALGREATRANGE` | `Hit Range` | Hit range for the great judgement of drum pedal chips |
| `DRUMPEDALGOODRANGE` | `Hit Range` | Hit range for the good judgement of drum pedal chips |
| `DRUMPEDALPOORRANGE` | `Hit Range` | Hit range for the poor judgement of drum pedal chips |
| `GUITARPERFECTRANGE` | `Hit Range` | Hit range for the perfect judgement of guitar chips |
| `GUITARGREATRANGE` | `Hit Range` | Hit range for the great judgement of guitar chips |
| `GUITARGOODRANGE` | `Hit Range` | Hit range for the good judgement of guitar chips |
| `GUITARPOORRANGE` | `Hit Range` | Hit range for the poor judgement of guitar chips |
| `BASSPERFECTRANGE` | `Hit Range` | Hit range for the perfect judgement of bass guitar chips |
| `BASSGREATRANGE` | `Hit Range` | Hit range for the great judgement of bass guitar chips |
| `BASSGOODRANGE` | `Hit Range` | Hit range for the good judgement of bass guitar chips |
| `BASSPOORRANGE` | `Hit Range` | Hit range for the poor judgement of bass guitar chips |

Note that all paths are relative to the path of the directory containing the `box.def` file.

All hit ranges are in in ± milliseconds, and applied to each chart within the music box.
If a hit range key is not assigned then the user's respective hit range is used instead.