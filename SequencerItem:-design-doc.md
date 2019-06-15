A `SequencerItem` contains timing data and an `id`.

It is intended to be subclassed to represent different kinds of playback item, such as chords for display, audio prompts and tempo changes.

## Timing data

There are two forms of timing data, `unresolved` and `resolved`.

`unresolved` timing data will apply to the item no matter where it is placed into a sequence.

## `type`

Returns the name of this class.

## `id`

The `id` is formed from the `id` of any parent item and the `uid` of the item itself, concatenated with `-` characters between. This allows a flattened tree to be returned to tree form and vice-versa and allows more efficient storage and editing of sequences.

The `uid` is formed from a hash digest of the raw JSON representation of the object, without any resolved timing data.

## `resolved`

Boolean

Whether the item has had resolved timings calculated.

## `parent`

A reference to a parent `SequencerItem`, or `null` for root-level items.

## `reviver`

Used to hydrate/transform JSON plain objects into SequencerItems

## `static parse`

Parse a JSON tree into SequencerItems and their subclasses

## `static registerReviver`

Used by subclasses to let the parser know they require special reviving, using the supplied function.