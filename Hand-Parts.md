In Synthesia's settings for a particular song, you can [mark each part](http://www.synthesiagame.com/support/guide/songSetup) as being associated with the left hand, right hand, background notes, or some combination of each using the [hand splitting tool](http://www.synthesiagame.com/support/guide/assignHands).  These steps give Synthesia fine-grained information about how every note in a song should be treated: played by the user, by Synthesia in the background, or not at all depending on which hand and mode the user selects.

The metadata editor can extract this `Parts` information and store it in a .synthesia file so it can be shared with others.  This allows third-party songs with more than two tracks to appear with the Melody/Rhythm/Recital buttons available immediately instead of requiring intervention from the user.

## Parts

Since Synthesia 10, a more robust system has supplanted the legacy `HandParts` metadata field.  (See below for historical `HandParts` information.)  `HandParts` can be trivially upgraded to `Parts` by loading the song in Synthesia 10 or later.  The upgrade is automatic.  After closing Synthesia, the new `Parts` will be written to Synthesia's data folder, ready for metadata import.

Not only can `Parts` express much more than the older format, but other benefits include the typical case being more compact (by using an [RLE](http://en.wikipedia.org/wiki/Run-length_encoding) scheme), no longer relying on a proprietary "ConfigHash", the result is human readable, and automatic tools can easily generate the markup.

Here is an informal description of the grammar:
* Use `L`, `R`, `B`, `X`, or `-` to denote the "next" note belongs to the left hand, right hand, is a background note, should be discarded by Synthesia, or should not be changed (from a previous instructions or the default value), respectively.  Here "next" refers specifically to the physical ordering of note events in each track of the original music file.  Specifying `LLLRXBB` would indicate three notes that belong to the left hand, one to the right, one that should be ignored, and two background notes.
* Any `L`, `R`, `B`, or `X` instruction may be followed by an integer.  This will assign the next N notes to that part.  So `L45 R3` would assign the first 45 notes to the left hand and the next 3 to the right hand.
* Any `L`, `R`, `B`, or `X` instruction may be followed by `A`.  This will assign that part to **all** notes in the track.  Using `A` resets the note pointer back to the start of the track.  Instructions using `A` generally only make sense as the first instruction after changing tracks.
* Whitespace is ignored and can be used almost anywhere.  The exception is that individual instructions (with their associated `A` or numeric parameters) are treated atomically.  *Good*: `L5`  *Bad*: `L 5`
* Jump to assigning hands to notes in a different track with `tN:` where N is an integer.  So `t14:LA` would set all of track 14 to the left hand.  (Tracks are zero-based.)
* Instructions override previous instructions.  So `t1:RA LA` would set track 1 to "All notes belong to the right hand" followed by "All notes belong to the left hand".  The end result is that all notes belong to the left hand.
* Use `mN:` to jump to a different measure in the current track.  Measures are ones-based.  `t2: RA m7: --L3` will assign all of track 2 to the right hand, except for the 3rd, 4th, and 5th consecutive notes following the start of measure 7 (assigned to the left hand instead).

The default track and measure (when left unspecified) are 0 and 1 respectively.  Measure is reset to 1 after a track instruction.  All notes default to `B` or "Background" notes.

Everything for the same song goes in one string.  This is perfectly valid: `t1:LAt2:RAm9:L4`, but whitespace is encouraged.  This expresses the same parts while being easier to read:
```
t1:LA
t2:RA m9:L4
```

## Example
Here is the `Parts` field for _Sevivon, Sov, Sov, Sov_, from [G Major Music Theory](http://www.gmajormusictheory.org/Freebies/freebies.html).
```
t1:RA t2:LA
```


## Config Hash (**LEGACY!**)
**Since Synthesia 10, the `HandParts` field in .synthesia files is only used once at song load to migrate to the new `Parts` field.  This section remains intact for posterity and as a historical curiosity.**

Synthesia hashes all the notes (pitch, start, end) for a given hand and uses it as a thumbprint to identify that part.  It is more durable than remembering a MIDI filename and less brittle than using a whole-file MIDI hash.

The hashing method is proprietary, though it attempts to even be durable across changes such as MIDI PPQN or shifting where the notes are inside the timeline.  So long as it's the exact same sequence of notes it doesn't matter when it starts, which track it was on, whether it's composed of more than one track, or whether background tracks have subsequently been added or removed.  The config hash should still match.

In a .synthesia metadata file, the `HandParts` field for a `Song` element contains either one or three (semi-colon delimited) config hashes depending on whether hands are specified individually or simply as "both hands".

If specified individually, the config hashes for the left, right, and both hands are provided in that order.

If only the "both hands" hash is known, that can be provided alone.
