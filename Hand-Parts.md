In the advanced view of the track settings screen in Synthesia, you can mark a track as being associated with the left, right, or both hands.  This marks the "config hash" for that individual track in the data files of Synthesia with that association.  This is useful because it can allow the simple view to be used.

The metadata editor then extracts those "config hashes" and stores them in a .synthesia file so they can be shared with others.  This allows a song with more than two tracks to use the simple view automatically.

## Config Hash
Synthesia hashes all the notes (pitch, start, end) for a given hand and uses it as a thumbprint to identify that part.  It is more durable than remembering a MIDI filename and less brittle than using a whole-file MIDI hash.

The hashing method is proprietary, though it attempts to even be durable across changes such as MIDI PPQN or shifting where the notes are inside the timeline.  So long as it's the exact same sequence of notes it doesn't matter when it starts, which track it was on, whether it's composed of more than one track, or whether background tracks have subsequently been added or removed.  The config hash should still match.

In a .synthesia metadata file, the `HandParts` field for a `Song` element contains either one or three (semi-colon delimited) config hashes depending on whether hands are specified individually or simply as "both hands".

If specified individually, the config hashes for the left, right, and both hands are provided in that order.

If only the "both hands" hash is known, that can be provided alone.