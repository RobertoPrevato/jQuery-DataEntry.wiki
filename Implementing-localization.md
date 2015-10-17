The DataEntry widget requires an utility to implement client side localization, which is used to display proper error messages.

Currently, the jQuery-DataEntry widget supports only this library:
* [I.js](https://github.com/RobertoPrevato/I.js)

The DataEntry widget itself only requires support for scoped translations, and templates containing mustaches ({{ }}) (see example below).

## Example of localization implemented using I.js
This example shows how to implement localization using [I.js](https://github.com/RobertoPrevato/I.js).
First, load the i.js library, in the desired way, for example:
```html
  <script src="scripts/libs/i.js"></script>
```
Then, make sure that its **regional** object is extended with the required texts (and cultures):
```js
_.extend(I.regional, {
  
  "en": {
    "errors": {
      "emptyValue": "The field cannot be empty",
      "notInteger": "The value is not a valid integer",
      "minValue": "The minimum value is {{min}}",
      "maxValue": "The maximum value is {{max}}",
      "invalidValue": "The value is invalid",
      "canContainOnlyLetters": "The field can contain only letters",
      "canContainOnlyDigits": "The field can contain only digits",
      "mustBeChecked": "This must be checked"
    }
  }
  
});
```

Please refer to the [live demo](http://ugrose.com/content/demos/jqdataentry/index.html) and to the source code, to see a working example using I.js.