A Synthesia metadata file is an XML file that contains extra information related to one or more music (MIDI, etc.) files that Synthesia can use to enhance your experience.  The file has an extension of .synthesia and must either be in one of the folders scanned by Synthesia or in the same directory as the song you're playing.

## Metadata File Contents
A Synthesia metadata file is strictly XML 1.0.  Unicode is allowed and encouraged.

The top-level element is always `SynthesiaMetadata`.  It must contain a `Version` attribute set to an integer (always 1 for now).  It can contain two children: `Songs` and `Groups`.

The `Songs` element contains child `Song` elements.  Likewise, the `Groups` element contains any number of possibly-nested child `Group` elements.

### Song
Every `Song` must contain a single `UniqueId` attribute set to the base-64 encoded MD5 hash of the music file to which this `Song` entry refers.  Beyond that, all of the following attributes are optional.  Provide as many as you like:
- Title : string
- Subtitle : string
- Rating : integer [0-100]
- Difficulty : integer [0-100]
- BackgroundImage : string (relative path from this metadata file to an image)
- Composer : string
- Arranger : string
- Copyright : string
- License : string
- MadeFamousBy : string
- [[FingerHints|Finger Hints]] : string
- [[Parts|Hand Parts]] : string
- [[HandParts|Hand Parts]] : string
- Tags : semi-colon separated list of free-form string descriptor tags.
- Bookmarks : semi-colon separated list of an integer (1 or greater) measure number optionally followed by a comma and free-form string description.

### Group
A `Group` may have additional nested `Group` elements.  Every group has a `Name` attribute that will be displayed in Synthesia's song library.

Beyond that, each `Group` contains one or more `Song` elements (as above) where only the `UniqueId` attribute matters and is used as an index to an entry in the `Songs` element.

## Example File
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<SynthesiaMetadata Version="1">

  <Songs>
    <Song Version="1" UniqueId="1234" Title="Some Song Title" Rating="75" Bookmarks="1,Intro;15;24,Chorus;36" />
  </Songs>

  <Groups>
    <Group Name="Test Group">
      <Song UniqueId="1234" />
    </Group>
  </Groups>

</SynthesiaMetadata>
```