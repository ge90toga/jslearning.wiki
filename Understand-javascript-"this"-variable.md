# Understand javascript "this" variable

The this reference ALWAYS refers to (and holds the value of) an object—a singular object—
and it is usually used inside a function or a method, although it can be used outside a function in the global scope. When we strict mode, this holds the value of **undefined** in global functions and in anonymous
functions that are not bound to any object.

***

"this" is not assigned a value **until** an object invokes the function "where this is defined". Let’s call the function where this is defined the “this Function.” 

Even though it appears this refers to the object where it is defined, it is **NOT UNTIL** an object invokes the this Function that this is actually **assigned** a value. And the value it is assigned is based exclusively on the object that invokes the "this Function".

A warm up example:
```javascript
var person = {
    firstName:"Penelope",
    lastName:"Barrymore",
    // Since the "this" keyword is used inside the showFullName method below, and the showFullName method is defined on the person object,​
    // "this" will have the value of the person object because the person object will invoke showFullName ()​
    showFullName:function () {
        console.log (this.firstName + " " + this.lastName);
    }
​
}
​
person.showFullName (); // Penelope Barrymore
```

And consider this basic jQuery example with of this:
```javascript 
// A very common piece of jQuery code​
​
$ ("button").click (function (event) {
// $(this) will have the value of the button ($("button")) object​
​// because the button object invokes the click () method​
console.log ($ (this).prop ("name"));
});

```
The reason $(this) is bound to the button object is because the 
jQuery library binds $(this) to the object that invokes the click method. Therefore, 
even though $(this) is defined inside an **anonymous** function that cannot itself access the “this” variable on the outer function.

***

### Context
we switch the context to another object 
by invoking the function with another object.
The object that invokes the this Function is in context, 
and we can change the context by invoking the this Function with another object; 
then this new object is in context.

```javascript
var person = {
   firstName   :"Penelope",
   lastName    :"Barrymore",
   showFullName:function () {
​// The "context"​
console.log (this.firstName + " " + this.lastName);
 }
}

// The "context", when invoking showFullName, is the person object, when we invoke the showFullName () method on the person object.​
​// And the use of "this" inside the showFullName() method has the value of the person object,​
person.showFullName (); // Penelope Barrymore​

// If we invoke showFullName with a different object:​
​var anotherPerson = {
    firstName:"Rohit",
    lastName: "Khan"
};

```

***
1) Fix this when used in a method passed as a callback

```javascript
// We have a simple object with a clickHandler method that we want to use when a button on the page is clicked​
var user = {
    data:[  
        {name:"T. Woods", age:37}, 
        {name:"P. Mickelson", age:43}
    ],
    clickHandler:function (event) {
    var randomNum = ((Math.random () * 2 | 0) + 1) - 1; // random number between 0 and 1​
​
    // This line is printing a random person's name and age from the data array​
    console.log (this.data[randomNum].name + " " + this.data[randomNum].age);}
    }
​
    // The button is wrapped inside a jQuery $ wrapper, so it is now a jQuery object​
    // And the output will be undefined because there is no data property on the button object​
    $ ("button").click (user.clickHandler); // Cannot read property '0' of undefined

```
Since button calls the clickHandler,  the clickHandler () method itself will 
be executed with the button object as the context to which “this” now refers. 
### We can fix it by adding:
```javascript
$("button").click (user.clickHandler.bind (user)); // P. Mickelson 43
```

2) Fix this inside closure

It is important to take note that closures **cannot** access the outer function’s this variable 
by using the this keyword because the this variable is **accessible only** by the function itself
```javascript
  var user = {
    tournament:"The Masters",
    data      :[
    {name:"T. Woods", age:37},
    {name:"P. Mickelson", age:43}
    ],
​
    clickHandler:function () {
        this.data.forEach (function (person) {
        // But here inside the anonymous function (that we pass to the forEach method), "this" no longer refers to the user object.​
        // This inner function cannot access the outer function's "this"​
   
        console.log ("What is This referring to? " + this); //[object Window]​
        console.log (person.name + " is playing at " + this.tournament);
        // T. Woods is playing at undefined​
        // P. Mickelson is playing at undefined​
        }
​
    }
​
    user.clickHandler(); // What is "this" referring to? [object Window]

```
#### solution to fix
we add the following code before the forEach function
```javascript
var theUserObj = this;
```

3) The "this Method" is assigned to a variable
```javascript
// This data variable is a global variable​
var data = [
    {name:"Samantha", age:12},
    {name:"Alexis", age:14}
 ];
​
var user = {
    // this data variable is a property on the user object​
    data    :[
        {name:"T. Woods", age:37},
        {name:"P. Mickelson", age:43}
    ],
    showData:function (event) {
        var randomNum = ((Math.random () * 2 | 0) + 1) - 1; // random number between 0 and 1​
    ​
        // This line is adding a random person from the data array to the text field​
        console.log (this.data[randomNum].name + " " + this.data[randomNum].age);
    }
​
}
​
// Assign the user.showData to a variable​
var showUserData = user.showData;
​
// When we execute the showUserData function, the values printed to the console are from the global data array, not from the data array in the user object​
//​
showUserData (); // Samantha 12 (from the global data array)​
```

#### solution to fix
```javascript
// Bind the showData method to the user object​
var showUserData = user.showData.bind (user);
​
// Now we get the value from the user object, because the <em>this</em> keyword is bound to the user object​
showUserData (); // P. Mickelson 43
```

#### 4) function borrowing

```javascript

// We have two objects. One of them has a method called avg () that the other doesn't have​
// So we will borrow the (avg()) method​
var gameController = {
    scores  :[20, 34, 55, 46, 77],
    avgScore:null,
    players :[
        {name:"Tomy", playerID:987, age:23},
        {name:"Pau", playerID:87, age:33}
    ]
}

var appController = {
    scores  :[900, 845, 809, 950],
    avgScore:null,
    avg     :function () {
        // The function doesn't returen anything
        var sumOfScores = this.scores.reduce (function (prev, cur, index, array) {
            return prev + cur;
        });

        this.avgScore = sumOfScores / this.scores.length;
    }
}

gameController.avgScore = appController.avg();

// If we run the code below,​ the gameControler.avgScore is undefined
// since this refers appController as it is being invoked on the appController
gameController.avgScore = appController.avg();
```
#### solution to fix

```javascript
var gameController = {
    scores  :[20, 34, 55, 46, 77],
    avgScore:null,
    players :[
        {name:"Tomy", playerID:987, age:23},
        {name:"Pau", playerID:87, age:33}
    ]
}

var appController = {
    scores  :[900, 845, 809, 950],
    avgScore:null,
    avg     :function () {
        // The function doesn't returen anything
        var sumOfScores = this.scores.reduce (function (prev, cur, index, array) {
            return prev + cur;
        });

        this.avgScore = sumOfScores / this.scores.length;
    }
}

appController.avg.apply (gameController);

console.log (gameController.avgScore); // 46.4

console.log (appController.avgScore);

appController.avg.apply (appController);

console.log (gameController.avgScore); // 46.4

console.log (appController.avgScore); //876
```