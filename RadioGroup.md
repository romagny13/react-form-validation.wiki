# RadioGroup

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
name | `string` | |<p align="center">X</p>| form element name
dataSource | `array` | |<p align="center">X</p>| all values  (example: ['a','b','c'])
value | `string` | |  | checked value (example: 'a')
renderFunction | `func` | |  | allow to `customize rendering`
onValueChange | `func` | |  | notifcation with with form element `name` and current `value`
onTouch | `func` | |  | notification on touch / blur with form element `name`

_Example:_

```xml
<RadioGroup name="preference" dataSource={["a", "b", "c"]} value={model["preference"]} onValueChange={onValueChange} />
```