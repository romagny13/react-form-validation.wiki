# Input

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
name | `string` | |<p align="center">X</p>| form element name
value | `string` or `number` (for input type number and range) | |  | the value to display
type | `string` | `text` |  | input type (`email`, `password`, `search`, `file`, `color`, `date`, `month`, `time`, `week`, `tel`, `url`, `number`, `range`) 
onValueChange | `func` | |  | notifcation with with form element `name` and current `value`
onTouch | `func` | |  | notification on touch / blur with form element `name`

Shortcuts:
* _Text_
* _Email_
* _Search_
* _File_
* _Number_
* _Range_
* _Color_

_Examples:_

_Input type text_

```xml
<Input id="firstname" name="firstname" value={model["firstname"]} onValueChange={onValueChange} className="form-control" autoFocus />
```
Or
```xml
<Text id="firstname" name="firstname" value={model["firstname"]} onValueChange={onValueChange} className="form-control" autoFocus />
```

_Number_

```xml
 <Input type="number" id="age" name="age" value={model["age"]} onValueChange={onValueChange} className="form-control" />
```
Or
```xml
 <Number id="age" name="age" value={model["age"]} onValueChange={onValueChange} className="form-control" />
```

_Date_

```html
<Input type="date" id="date" name="date" value={model["date"]} onValueChange={onValueChange} className="form-control" />
```