# Control Properties
[[https://img.shields.io/badge/progress-wip-yellow.svg]]

Within the name field (`"name@inherit": { ...`), you can add one other control after the `@` to "inherit" properties from another object, including type.

| Name | Value Type | Description |
| ---: | :---: | :--- |
| `type` | String (Type) | Specifies the object type of a non-inherited object. |
| `size` | Array [2, String] | Specifies the size in the format: ` "size": [ "100% - 1px", "100%c" ] ` Size values may also be `"default"`. |
| `controls` | Array [x, Object] | Contains more controls. These must be one named control per Object. Since JSON arrays don't have named objects, you must set each object up like this: `{ "name": {...} }`. |
| `anchor_from` | String | Value i.e. `"top_left"` which is where on the object the anchor point is. |
| `anchor_to` | String | Value like `anchor_from`. Where on the parent the anchor point anchors *to*. |
| `color` | String (Color code) | Color code value. Sets the object's color. Most effective/used on `label`s. |
| `offset` | Array [2, Number] | X and Y offset. |
| `orientation` | String | Value is `vertical` or `horizontal` <sup>[assumed]</sup> . Sets the orientation of the `stack_panel`. |
| `texture` | String | Used in `image`s to set the actual image. |
| `layer` | Number | Z-position/layer of control. |
| `alpha` | Number | Transparency of the object. |
| `text` | String | Text to be displayed on a `Label`. |
| `bindings` | Array [x, Object] | <sup>[Yet to be updated.]</sup> |
| `max_size` | Array [2, Object] | Maximum size for dynamically expanding objects. |
| `button_mappings` | Array [x, Object] | Button mappings<sup>[How does this work?]</sup>. |
| `visible` | String or T/F | Conditions under which, or whether, the control is visible. |
| `ignored` | String or T/F | Conditions under which, or whether, the control is ignored. |


Sometimes, control properties begin with `$`: these properties relate to the control it was inherited from, or variables.