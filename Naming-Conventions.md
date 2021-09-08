### Use [lowerCamelCase](http://wiki.c2.com/?LowerCamelCase) for variables, properties and function names

Variables, properties and function names should use lowerCamelCase. They should also be descriptive. Single character variables and uncommon abbreviations should generally be avoided.

Right:
```
var adminUser = db.query(‘SELECT * FROM users …’);
```

Wrong:
```
var admin_user = db.query(‘SELECT * FROM users …’);
```

### Use [UpperCamelCase](http://wiki.c2.com/?UpperCamelCase) for class names

Class names should be capitalised using UpperCamelCase.

Right:
```
function BankAccount() {
}
```

Wrong:
```
function bank_Account() {
}
```

### Use UPPERCASE for Constants

Constants should be declared as regular variables or static class properties, using all uppercase letters.

Right:
```
var SECOND = 1 * 1000;
function File() {
}
File.FULL_PERMISSIONS = 0777;
```

Wrong:
```
const SECOND = 1 * 1000;
function File() {
}
File.fullPermissions = 0777;
```
