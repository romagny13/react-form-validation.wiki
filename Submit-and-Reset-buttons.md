# Submit

The submit button is disabled (+ className added `disabled`) if have errors

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
errors | `object` | |  | the errors (example: {} or undefined with no error and {firstname:'This field is required'})

_Example:_

```xml
<Submit value="Submit" errors={errors} className="btn btn-default" />
```

# Reset

props | type | default | required | description 
-------- |  -------- |  -------- |  -------- |  -------- 
initialState | `object` | |  | the initial state of the form (with model, errors, etc.)

_Example:_

Initial State:

```js
 this.state = {
    // form model
    model: {
        firstname: 'Marie',
        lastname: 'Bellin',
        email: '',
        password: 'Secret',
        confirmPassword: '',
        likes: ['Milk', 'Cakes'],
        list: 'b',
        file: '',
        agree: false
    },
    submitted: false,
    errors: {},
    touched: {}
};
```

```xml
<Reset value="Reset" initialState={initialState} onReset={onReset} className="btn btn-warning" />
```
handle on reset

```js
 onReset(initialState) {
    this.setState(initialState);
}
```
