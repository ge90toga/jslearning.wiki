```javascript
// due to pass by reference, there is no way you cloud get around this let or IIFE if you are dealing with object

for (var a = {index:1}; a.index <= 5; ++a.index) {
    (function (b) {
        setTimeout(function () {
            console.log(b.index);
        }, b.index * 1000);
    })(a)
}


for (var a = {index: 1}; a.index <= 5; ++a.index) {
    let b = a;

    (function (c) {
        setTimeout(function () {
            console.log(c.index);
        }, c.index * 1000);
    })(b);
}

```