Adds retriggering/ratchets to the given clip based on a list of values, another clip, or itself as the source. The ratchets produced can be scaled and shaped in various ways.

## Parameters
Aliases for parameters are listed in *italic*.

Name | Description
--- | ---
<list of [Number](#parameter-types)> | A list of values specifying the number of retriggers the current note will be split into. For instance, passing a list of 1 4 6 will keep the first note as is, the second note will be split in four, the third note will be split in six, after which it will cycle back around so that the fourth note will be kept as is, and so on.
&#8209;autoscale<br>*&#8209;auto* | <p>When using another clip to control the ratcheting amount, this option controls whether the control sequence should be scaled so that the lowest note corresponds to the minimum ratchet value and the highest note corresponds to the maximum ratchet value. For instance, if the lowest note in the control clip is D3, and the highest note is F4, then D3 will yield the minimum ratchet amount of 1, while F4 will yield the maximum ratchet amount of 15 (F4 - D3 = 15).</p><p>When this option is not specified, the default behaviour is that the ratchet range begins at the lowest note rounded down to the nearest octave boundary (i.e. C) and ends with the highest note rounded up to the nearest octave boundary.</p>
&#8209;by&nbsp;Clip reference | Specifies a clip to be used to control the ratcheting.
&#8209;mode&nbsp;Velocity&#124;**Pitch** |
&#8209;shape&nbsp;**Linear**&#124;EaseInOut&#124;EaseIn&#124;EaseOut | 
&#8209;strength&nbsp;Decimal number: **1.0** |
&#8209;velocitytostrength<br>*&#8209;veltostr* | 

## Aliases

- rat

## Examples

