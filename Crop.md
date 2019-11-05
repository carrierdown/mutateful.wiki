Crops a clip to the desired length, or within the desired region.

Crop takes one or two musical fractions as parameters. If one parameter is specified, it will be treated as the new length of the clip (i.e. anything following this will be removed). If two parameters are specified, it will be treated as a region (i.e. *start from* and *length of region*) where anything outside these bounds will be removed.

## Examples

`=a1 crop 2`

Crops a1 so that anything beyond the length of 2 bars is removed.

`=a1 crop 1/4 2`

Crops a1 to a region starting one quarter note into the clip, and lasting for 2 bars.