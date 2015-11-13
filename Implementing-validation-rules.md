## Dynamic validation
To implement dynamic validation, define the validation as a function that returns validation rules.
```js
  /* dataentry schema */
  schema: {
    propertyOne: {
      //This validation is dynamic
      validation: function () {
        //the function is called in the context of the scope (Angular); or model (Knockout); or form element (basic plugin usage)
        var rules = [];
        if (someCondition)
          return ["required"];
        //otherwise:
        return ["none"];
      }
    },
    propertyTwo: {
      //This validation is static
      validation: ["required"]
    }
  }
```