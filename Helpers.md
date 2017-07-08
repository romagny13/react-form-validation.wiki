# Helpers

## ValidationHelper

**validateValue**

```js
let model = {
    firstname: '',
    lastname: ''
};

let validations = {
 firstname: [required('Firstname required')],
 lastname: [required('Lastname required')]
};

let value = model['lastname'];

let error = ValidationHelper.validateValue(model,value,validations);
// error => 'Lastname required'
```

**validateProperty**

```js
let error = ValidationHelper.validateProperty(model, 'lastname', validations);
// error => 'Lastname required'
```

**validateAll**

```js
let errors = ValidationHelper.validateAll(model,validations);
// errors => {firstname: 'Firstname required', lastname: 'Lastname required'}
```

**hasErrors**

```js
let hasError = ValidationHelper.hasErrors(errors);
```

**countErrors**

```js
let count = ValidationHelper.countErrors(errors);
```
## FormHelper

**getElementValue**

```xml
<input name="firstname" value={model["firstname"]} onChange={this.onValueChange} />
```

```js
 onValueChange(event) {
    let name = event.target.name;
    let value = FormHelper.getElementValue(event.target);

    let model = this.state.model;
    model[name] = value;

    this.setState({
        model
    });
}
```