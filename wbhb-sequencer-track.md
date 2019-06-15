`wbhb-sequencer-track` is an element
* **JavaScript Class** `WBHBSequencerTrack`
* **HTML Element** `<wbhb-sequencer-track>`

## Functionality
* Displays a single sequencer track
* Area to left shows track information
* Rest of area is scrollable
* Scalable to show beats or bars

### Playback
* Scrolls automatically to match playhead position

### Editing
* Can be scrolled to edit different positions
* Accepts dragged items, placing them at dragged location

## Style
* metadata section is predominantly yellow
* scrollable section will show items
* small items (single beat/single bar) will be round pips, like `wbhb-tempo-adjust` drag handle. Will display like longer items on hover
* longer items (multi beat/multi bar) will have same pip, and elongated obround section, displaying data

## Properties
* `items` an array of `Item` objects