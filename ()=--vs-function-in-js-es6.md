```javascript
var square = x => x * x;
console.log(square(9));
/*
  Arrow functions does not bind this to function, nor have the arguments object.
*/
var user = {
  name: 'Andrew',
  sayHi: () => {
    console.log(arguments);
    // arguments global object
    console.log(`Hi. I'm ${this.name}`);
    // undefined here
  },
  sayHiAlt () {
    console.log(arguments);
    console.log(`Hi. I'm ${this.name}`);
    //
  }
};

user.sayHi(1, 2, 3);

```
