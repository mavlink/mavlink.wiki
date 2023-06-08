## Schema Overview

This provides an overview of the structure of a MAVLink XML file.

Next to the tag or attribute name, the superscript is a regular expression that indicates how many elements might be present.
For example `*` means "0 or more", `+` means "1 or more",  `{m,n}` indicates either in the range of m and n elements, {m} indicates "m" elements required. 

The high level stucture of MAVLink XML is:

- `mavlink`
  - `include`<sup>*</sup>: Files build into library with this file.
  - `version`<sup>{0,1}</sup>: Common message version number
  - `dialect`<sup>{0,1}</sup>: Dialect version number
  - `enums`<sup>{0,1}</sup>
    - `enum`<sup>*</sup> (The `MAV_CMD`enum defines commands and mission items as `entry` values)
      - `entry`<sup>*</sup> 
        - `param`<sup>*</sup> (only in MAV_CMD enum)   
  - `messages`<sup>{0,1}</sup>
    - `message`<sup>*</sup>

Enums can have the following attributes and entries.
Note that only the `enum` with name `MAV_CMD` has `entry` values that have `param` values, so they are not shown.

- `enum`
  - (attributes):
    - `name`<sup>{1}</sup>
    - `bitmask`<sup>{0,1}</sup> (`true` | `false`)
  - (`wip` | `deprecated`) <sup>{0,1}</sup>
  - `description`
  - `entry`<sup>*</sup>
    - (attributes):
      - `value`<sup>{1}</sup> (id)
      - `name`<sup>{1}</sup>
    - `description`<sup>{0,1}</sup> 
    - (`wip` | `deprecated`)<sup>{0,1}</sup>: 

MAV_CMD are defined in an `enum` with `name="MAV_CMD"` and `value="16"`.
Each MAV_CMD is its own `entry`.

`entry`:
  - (attributes)
    - `value`<sup>{1}</sup> (an id number)
    - `name`<sup>{1}</sup>
    - (`hasLocation` | `isDestination`) <sup>{0,1}</sup>
  - (`wip` | `deprecated`) <sup>{0,1}</sup>
  - `description` <sup>{1}</sup>

  - `param` <sup>{0,7}</sup>
    - `description` <sup>{1}</sup>
    - `attributes`
      - `index`<sup>{1}</sup> [1-7]
      - `label`<sup>{0,1}</sup>
      - `units`<sup>{0,1}</sup>
      - `enum`<sup>{0,1}</sup>
      - `decimalPlaces`<sup>{0,1}</sup>
      - `increment`<sup>{0,1}</sup>
      - `minValue`<sup>{0,1}</sup>
      - `maxValue`<sup>{0,1}</sup>
      - `reserved`<sup>{0,1}</sup> (for future use, default false)
      - `default`<sup>{0,1}</sup> (default value of 0 or NaN, intended for reserved params).

Each message has the following form.

- `message`<sup>*</sup>
  - (attributes)
    - `id`<sup>{1}</sup>
    - `name`<sup>{0,1}</sup>
  - (`wip` | `deprecated`) <sup>{0,1}</sup>
  - description<sup>{1}</sup>
  - `field`<sup>+</sup>
    - (attributes)
      - `type`<sup>{1}</sup>
      - `name`<sup>{1}</sup>
      - `enum`<sup>{0,1}</sup> (or units)
      - `display`<sup>{0,1}</sup> ('bitmask')
      - `units`<sup>{0,1}</sup>
      - `print_format`<sup>{0,1}</sup> (?)
      - `default`<sup>{0,1}</sup> (?)
      - `instance`<sup>{0,1}</sup>
      - `invalid`<sup>{0,1}</sup>
    - (tag content) A description
