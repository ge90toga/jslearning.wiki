# Understand javascript "this" variable
In most cases, the value of this is determined by how a function is called. 
## 1. Global context
In the global execution context (outside of any function), this refers to the global object, whether in strict mode or not.

## 2.Function context

not in strict mode, and because the value of this is not set by the call, this will default to the global object:
```javascript
function a() {
    console.log('1: ', this);
    this.name = "Linus Quan";
}

a();

var b = function () {
    console.log(this);
};
```

