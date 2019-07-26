### Closure:- [resource](https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4)
Closure is feature in JavaScript where an inner function have access of outer function.

A closure have access of three scope.
1. it's own scope.
2. Parent function scope.
3. Global scope.
            
Example:- 

function outer() {

        var x =10;
        function inner() {
             return x + 10;
          }
  return inner;

}

    var A = outer();
    A(); // it will return 20.
