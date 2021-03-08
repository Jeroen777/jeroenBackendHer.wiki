### Looping & high order functions

https://www.dofactory.com/tutorial/javascript-loops

* for statement
* do...while statement
* while statement
* labeled statement
* break statement
* continue statement
* for...in statement
* for...of statement

## higher order functions 
A Higher-Order function is a function that receives a function as an argument or returns the function as output.
  
For example, Array.prototype.map, Array.prototype.filter and Array.prototype.reduce are some of the Higher-Order functions built into the language.

### Not higher order function
```javascript
const arr1 = [1, 2, 3];
const arr2 = [];
for(let i = 0; i < arr1.length; i++) {
  arr2.push(arr1[i] * 2);
}
// prints [ 2, 4, 6 ]
console.log(arr2)
```
### Higher order function
```javascript
const arr1 = [1, 2, 3];
const arr2 = arr1.map(item => item * 2);
console.log(arr2);
```
## Progressive Enhancement
https://www.marketingtermen.nl/begrip/progressive-enhancement

Progressive enhancement is een principe binnen webontwikkeling dat er voor zorgt dat websites en webapplicaties die moderne technologieën gebruiken toch zullen werken in browsers waarin deze functies niet worden ondersteund.

Het ontwikkelen van een basisversie zonder toeters en bellen, die optioneel wordt verrijkt, komt ten goede aan de toegankelijkheid en de gebruiksvriendelijkheid van een website. Doordat deze basisversie is gebaseerd op 'gewone' HTML zijn websites die uitgaan van progressive enhancement doorgaans ook beter geoptimaliseerd voor zoekmachines.
