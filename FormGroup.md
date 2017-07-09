# FormGroup and CompleteFormGroup

**CompleteFormGroup** allow to show error, success and feedback

* The **error message** is displayed (in a `span`) if **canChangeValidationState** is **true** and **error** is defined
* If **renderFeedback** is **true** (false by default) a **span with a glyphicon** remove is displayed
* If **renderSuccess** is **true** (false by default) and **canChangeValidationState** is **true** with **no error**, a **span with a glyphicon** ok is displayed

* _2 states_ with _no renderSuccess_: "normal" and "error"
* _3 states_ with _renderSuccess_: "start", "error" and "success"

props | type | default | description 
-------- |  -------- |  -------- |  -------- 
error | `string` | | the error message 
canChangeValidationState | `boolean` | `false` | allow display error / success / feedback 
renderFeedback  | `boolean` | `false` | render feedback if true
renderSuccess | `boolean` | `false` | render success if true
className | `string` | `form-group` | group class name
errorClassName | `string` | `has-error` | class added on group div with error
successClassName | `string` | `has-success` | class added on group div with success
feedbackClassName | `string` | `has-feedback` | class added on group div with feedback
errorFeedbackClassName | `string` | `fa fa-times feedback` * | class with font icon added on span that displays feedback on error
successFeedbackClassName  | `string` | `fa fa-check feedback` * | class with icon added on span that displays feedback on success

_*: Use Font Awesome_

**FormGroup** allow to show error

props | type | default | description 
-------- |  -------- |  -------- |  -------- 
error | `string` | | the error message
canChangeValidationState | `boolean` | `false` | allow display error / success / feedback
className | `string` | `form-group` | group class name
errorClassName | `string` | `has-error` | class added on group div with error

_Examples:_

```xml
 <FormGroup error={errors["firstname"]} canChangeValidationState={submitted}>
    <Label htmlFor="firstname" className="control-label" asterisk>Firstname</Label>
    <Text id="firstname" name="firstname" value={model["firstname"]} onValueChange={onValueChange} className="form-control" autoFocus />
</CompleteFormGroup>
```

With _success_

```xml
 <FormGroup error={errors["firstname"]} canChangeValidationState={submitted} renderSuccess>
    <Label htmlFor="firstname" className="control-label" asterisk>Firstname</Label>
    <Text id="firstname" name="firstname" value={model["firstname"]} onValueChange={onValueChange} className="form-control" autoFocus />
</FormGroup>
```

With _no error_ displayed

```xml
<CompleteFormGroup>
    <Label>Note</Label>
    <TextArea name="note" value={model["note"]} onValueChange={onValueChange} className="form-control" rows="5" />
</FormGroup>
```

## Create a custom FormGroup

Example with feedback

```js
const CustomFormGroup = ({ canChangeValidationState, error, children, onValueChange }) => {

    return (
        <FormGroup className={canChangeValidationState ? error ? 'form-group has-error has-feedback' : 'form-group has-success has-feedback' : 'form-group'} error={error} canChangeValidationState={canChangeValidationState} renderSuccess>
            {children}
            {canChangeValidationState && <FontIcon iconName={error ? "times" : "check"} className="feedback" />}
        </FormGroup>
    );
};
```