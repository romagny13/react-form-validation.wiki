# Form

**Form** with **noValidate** by default

_Example:_

```xml
 <Form onSubmit={onSubmit}>

    <FormGroup error={errors["firstname"]} canChangeValidationState={submitted} renderSuccess renderFeedback>
        <Label htmlFor="firstname" className="control-label" asterisk>Firstname</Label>
        <Text id="firstname" name="firstname" value={model["firstname"]} onValueChange={onValueChange} className="form-control" autoFocus />
    </FormGroup>

    <Submit value="Submit" errors={errors} />
    <Reset value="Reset" initialState={initialState} onReset={onReset} />

</Form >
```
