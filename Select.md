# Select

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
name | `string` | |<p align="center">X</p>| form element name
dataSource | `array` | |<p align="center">X</p>| all values  (example: ['a','b','c'])
value | `string` | |  | selected value (example: 'a')
onValueChange | `func` | |  | notifcation with with form element `name` and current `value`
onTouch | `func` | |  | notification on touch / blur with form element `name`

_Example:_

```xml
<Select name="list" dataSource={[1, 2, 3]} value={model['list']} onValueChange={onValueChange} className="form-control" />
```
