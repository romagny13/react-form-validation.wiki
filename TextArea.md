# TextArea

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
name | `string` | |<p align="center">X</p>| form element name
value | `string` | |  | the value to display
onValueChange | `func` | |  | notifcation with with form element `name` and current `value`
onTouch | `func` | |  | notification on touch / blur with form element `name`

_Example:_

```xml
 <TextArea name="note" value={model["note"]} onValueChange={onValueChange} className="form-control" rows="5" />
```