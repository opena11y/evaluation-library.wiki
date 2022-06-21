## Default role changes

Some of the roles for interactive `input` elements do not have a default role in ARIA in HTML specification.
The following are default roles added by the evaluation library for specific elements, so the evaluation library considers them something that needs to be labelled.  The changes are programmatically added in the `ariaInHtml.js` module.

| Element                | default role |
| ------------------     | ------------ |
| `form[accname]`        | `form`       |
| `form`                 | `generic`    |
| `input[type=color]`    | `textbox`    |
| `input[type=date]`     | `textbox`    |
| `input[type=datetime-local]` | `textbox`    |
| `input[type=file]`     | `button`     |
| `input[type=month]`    | `textbox`    |
| `input[type=password]` | `textbox`    |
| `input[type=time]`     | `textbox`    |
| `input[type=week]`     | `textbox`    |


NOTE: The `form` element should have the same conditional as the `section` element for being a landmark, essentially having a defined accessible name. 
