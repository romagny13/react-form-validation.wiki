# Password

An eye is visible if password is not empty. This eye allow to show password `on click` (change element type `password` to `text`)

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
name | `string` | |<p align="center">X</p>| form element name
value | `string` | |  | the password
onValueChange | `func` | |  | notifcation with with form element `name` and current `value`
onTouch | `func` | |  | notification on touch / blur with form element `name`
renderEye | `boolean` | `true` | | allow to render eye and show password

_Example:_

```xml
<Password id="password" name="password" value={model["password"]} onValueChange={onValueChange} className="form-control" placeholder="Password" />
```

Do not show eye

```xml
<Password id="password" name="password" value={model["password"]} onValueChange={onValueChange} className="form-control" placeholder="Password" renderEye={false}/>
```

Change the style 

```xml
<Password style={{ display: 'inline-block' }} id="password" name="password" value={model["password"]} onValueChange={onValueChange} placeholder="Password" />
```   