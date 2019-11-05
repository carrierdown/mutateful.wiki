Combines notes from two or more clips in an interleaved fashion.

## Parameters
Aliases for parameters are listed in *italic*.

Name | Description
--- | ---
&#8209;chunkchords<br>*&#8209;chunk* | Whether to group notes starting at the same position. For example, if you're interleaving two clips containing chords, you probably want the chords to remain together. The same often applies for beats when you have multiple hits triggering at once.
‑solo | 
‑mode Event&#124;**Time** | Controls whether the interleave algorithm should work with single note events, or pre-cut sections of the midi (Time). E.g. specifying time and setting -ranges to 1/16 will first slice both clips at these intervals before interleaving the resulting slices, even though each slice might contain more than one note event. The event mode on the other hand, will only focus on individual note events, except that it will treat notes starting simultaenously as one event when -chunkchords is specified.
‑ranges <list of Musical fraction: **1**> | Only applicable when used with -mode time. One or more musical fractions to describe how the clips will be sliced into chunks before interleaving.
‑repeats <list of Number: **1**><br>*-rep* | The number of times each note event or chunk of notes will be repeated. If more values are specified, these values will be cycled through. For instance, -repeats 1 2 will repeat all odd occurrences once, and all even occurrences twice.
‑skip | This is best described with the following two examples: Without skip, interleave would produce `-+-+-+` given the inputs `---` and `+++`. If -skip is specified, interleave would instead produce `-+-`.

## Aliases

- il
- ilev (short for `interleave -mode event`)

## Examples
