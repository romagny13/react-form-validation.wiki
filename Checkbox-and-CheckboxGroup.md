# Checkbox

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
name | `string` | |<p align="center">X</p>| form element name
checked | `boolean` | `false` |  | allow to check the checkbox
onValueChange | `func` | |  | notifcation with with form element `name` and `checked`
onTouch | `func` | |  | notification on touch / blur with form element `name`

_Example:_

```xml
<div className="checkbox"><Label asterisk><Checkbox name="agree" checked={model['agree']} onValueChange={onValueChange} />Agree to conditions</Label></div>
```

# CheckboxGroup

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
name | `string` | |<p align="center">X</p>| form element name
dataSource | `array` | |<p align="center">X</p>| all values  (example: ['a','b','c'])
values  | `array` | |<p align="center">X</p>| checked values (example: ['a','c'])
renderFunction | `func` | |  | allow to `customize rendering`
onValueChange | `func` | |  | notifcation with with form element `name` and current `values`
onTouch | `func` | |  | notification on touch / blur with form element `name`

_Example:_

```xml
<CheckboxGroup name="likes" dataSource={["Milk", "Cakes", "Nutella"]} values={model["likes"]} onValueChange={onValueChange} />
```
