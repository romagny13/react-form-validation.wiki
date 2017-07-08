# Label

Allow to display an asterisk (*) for required field if **asterisk** is **true** 

props | type | default | description 
-------- |  -------- |  -------- |  -------- 
asterisk  | `boolean` | `false` | allow to display asterisk
asteriskColor | `string` | `red` | asterisk color

_Example:_

```xml
<FormGroup>
    <Label htmlFor="firstname" className="control-label">Firstname</Label>
    <Text id="firstname" name="firstname" value={model["firstname"]} onValueChange={onValueChange}  />
</FormGroup>
```

With _asterisk_

```xml
<FormGroup>
    <Label htmlFor="firstname" className="control-label" asterisk>Firstname</Label>
    <Text id="firstname" name="firstname" value={model["firstname"]} onValueChange={onValueChange}  />
</FormGroup>
```