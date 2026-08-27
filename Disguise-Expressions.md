# Event Transport OSC
Description | Address | Expression |
-- | -- | -- |
Track Position | /d3/showcontrol/trackposition | `Timecode(currentTime)` |
Timecode Position | /d3/showcontrol/timecodeposition | `transport.beatToTimecode(currentBeat).__str__()` |
Current Section Tag | /d3/showcontrol/currentsectiontag | `format::{currentSectionTag:s}` |
Current Section Name | /d3/showcontrol/currentsectionname | `track.noteAtBeat(tack.findBeatOfLastSection(currentBeat))` |
Next Session Tag | /d3/showcontrol/nextsectiontag | `format::{nextSectionTag:s}` |
Next Session Name | /d3/showcontrol/nextsectionname | `track.noteAtBeat(track.findBeatOfNextSection(currentBeat))` |
Transport Status | /d3/showcontrol/transportstatus | `if(getByUID(Oxa83f5f47cf1fS517).status==1,"Engaged","Disengaged')` |
Timecode Status | /d3/showcontrol/timecodestatus | `transportmanager:show_transport.statusString` |
Incoming Timecode | /d3/showcontrol/incomingtc | `getByUID(0xa83f5f47cf1f5517).monitorString` |