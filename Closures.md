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

Note:- we have declare x variable inside outer function and x we can access inside inner function because of closure feature. when we declare variable inside outer function inner function preserve the scope of outer function.

Add three number using closure:-  a(2)(3)(5));
`

function a(x) {

	console.log('start');

	function b(y) {

		function c(z){

			return (x +y +z);

		}

		return c;

	}

	return b;

}

console.log('aa=' ,a(2)(3)(5));`