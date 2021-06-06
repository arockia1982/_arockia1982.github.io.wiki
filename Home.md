
Welcome to the _arockia1982.github.io wiki!
## Type Script - Basic Syntax

## Your First TypeScript Code
```javascript
var message:string = "Hello World" 
console.log(message)
```

## TypeScript ─ Keywords

| break |		as	|	any	   |	switch |
|--------|-----------|-----------|---------|
|case	|	if	|	throw	  |	else |
|var	|	number	|	string	  | 	get  |
|module	|	type	|	instanceof|	typeof|
|public	|	private	|	enum	|	export|
|finally	|	for|		while	|	void|
|null	|	super	|	this	|	new |
|in    | 	return	|	TRUE	   |	FALSE  |
|any |		extends	|	static	|	let|-
|package	|	implements|	interface|	function |
|new|		try	|	yield	|	const|
|continue |	do	|	catch	|            |


## Comments in TypeScript
Single-line comments ( // ) − Any text between a // and the end of a line is treated as a comment

Multi-line comments (/* */) − These comments may span multiple lines.

### Example:
```javascript
//this is single line comment 
 
/* This is a  
   Multi-line comment 
*/
```
### TypeScript and Object Orientation
Object − An object is a real time representation of any entity. According to Grady Brooch, every object must have three features −

* State − described by the attributes of an object

* Behavior − describes how the object will act

* Identity − a unique value that distinguishes an object from a set of similar such objects.

* Class − A class in terms of OOP is a blueprint for creating objects. A class encapsulates data for the object.

* Method − Methods facilitate communication between objects.

### Example: TypeScript and Object Orientation

```javascript
class Greeting { 
   greet():void { 
      console.log("Hello World!!!") 
   } 
} 
var obj = new Greeting(); 
obj.greet();
```

## The Any type
The any data type is the super type of all types in TypeScript. It denotes a dynamic type. Using the any type is equivalent to opting out of type checking for a variable.

## Built-in types

| Data type	|	Keyword	|	Description|
| ---------- | -------------- | ----------- |
| Number  |			number	|	Double precision 64-bit floating point values. It can be used to 					represent both, integers and fractions.
|String	|		string	|	Represents a sequence of Unicode characters |
|Boolean|			boolean	|	Represents logical values, true and false|
|Void	|		void|		Used on function return types to represent non-returning functions|
|Null	|		null	|	Represents an intentional absence of an object value.|
|Undefined|		undefined|	Denotes value given to all uninitialized variables|


|S.No.|	Variable| Declaration Syntax & Description|
|-----| ---------|-------------------------------|
|1.|	var name:string = ”mary” |The variable stores a value of type string|
|2.|	var name:string;| The variable is a string variable. The variable’s value is set to undefined by default|
|3.|	var name = ”mary” | The variable’s type is inferred from the data type of the value. Here, the variable is of the type string |
|4.|	var name; |The variable’s data type is any. Its value is set to undefined by default.|

Example: Variables in TypeScript
```javascript
var name:string = "John"; 
var score1:number = 50; 
var score2:number = 42.50
var sum = score1 + score2 
console.log("name"+name) 
console.log("first score: "+score1) 
console.log("second score: "+score2) 
console.log("sum of the scores: "+sum)
```

### TypeScript Variable Scope

* Global Scope − Global variables are declared outside the programming constructs. These variables can be accessed from anywhere within your code.

* Class Scope − These variables are also called fields. Fields or class variables are declared within the class but outside the methods. These variables can be accessed using the object of the class. Fields can also be static. Static fields can be accessed using the class name.

* Local Scope − Local variables, as the name suggests, are declared within the constructs like methods, loops etc. Local variables are accessible only within the construct where they are declared.


### Example: Variable Scope
```javascript
var global_num = 12          //global variable 
class Numbers { 
   num_val = 13;             //class variable 
   static sval = 10;         //static field 
   
   storeNum():void { 
      var local_num = 14;    //local variable 
   } 
} 
console.log("Global num: "+global_num)  
console.log(Numbers.sval)   //static variable  
var obj = new Numbers(); 
console.log("Global num: "+obj.num_val) 
```
### What is an Operator?
* Arithmetic operators
* Logical operators
* Relational operators
* Bitwise operators
* Assignment operators
* Ternary/conditional operator
* String operator
* Type Operator

### Arithmetic Operators

| Operator |	Description |	Example |
|-----| ---------|-------------------------------|
| + (Addition)|	returns the sum of the operands|	a + b is 15|
|- (Subtraction)|	returns the difference of the values|	a - b is 5|
|* (Multiplication)|	returns the product of the values|	a * b is 50|
|/ (Division)|	performs division operation and returns the quotient|	a / b is 2|
|% (Modulus)|	performs division operation and returns the remainder|	a % b is 0|
|++ (Increment)|	Increments the value of the variable by one|	a++ is 11 |
|-- (Decrement)|	Decrements the value of the variable by one|	a-- is 9|

### Relational Operators

| Operator |	Description |	Example |
|-----| ---------|-------------------------------|
|>|	Greater than|	(A > B) is False|
|<	|Lesser than	|(A < B) is True|
|>=|	Greater than or equal to|	(A >= B) is False|
|<=|	Lesser than or equal to	(A <= B) is True|
|==|	Equality|	(A == B) is false|
|!=|	Not equal|	(A != B) is True|

### Logical Operators

| Operator |	Description |	Example |
|-----| ---------|-------------------------------|
|&& (And)	|The operator returns true only if all the expressions specified return true|	(A > 10 && B > 10) is False|
||| (OR)|	The operator returns true if at least one of the expressions specified return true|	(A > 10 || B >10) is True|
|! (NOT)|	The operator returns the inverse of the expression’s result. For E.g.: !(>5) returns false|	!(A >10 ) is True|

### Bitwise Operators

| Operator |	Description |	Example |
|-----| ---------|-------------------------------|
|& (Bitwise AND)|	It performs a Boolean AND operation on each bit of its integer arguments.|	(A & B) is 2|
|\| (BitWise OR)	|It performs a Boolean OR operation on each bit of its integer arguments.	|(A | B) is 3|
|^ (Bitwise XOR)|	It performs a Boolean exclusive OR operation on each bit of its integer arguments. Exclusive OR means that either operand one is true or operand two is true, but not both.|	(A ^ B) is 1|
|~ (Bitwise Not)|	It is a unary operator and operates by reversing all the bits in the operand.	|(~B) is -4|
|<< (Left Shift)|	It moves all the bits in its first operand to the left by the number of places specified in the second operand. New bits are filled with zeros. Shifting a value left by one position is equivalent to multiplying it by 2, shifting two positions is equivalent to multiplying by 4, and so on.|	(A << 1) is 4|
|>> (Right Shift)|	Binary Right Shift Operator. The left operand’s value is moved right by the number of bits specified by the right operand.|	(A >> 1) is 1|
|>>> (Right shift with Zero)|	This operator is just like the >> operator, except that the bits shifted in on the left are always zero.|	(A >>> 1) is 1|

### Assignment Operators
| Operator |	Description |	Example |
|-----| ---------|-------------------------------|
|= (Simple Assignment)	|Assigns values from the right side operand to the left side operand	|C = A + B will assign the value of A + B into C|
|+= |(Add and Assignment)|	It adds the right operand to the left operand and assigns the result to the left operand.	|C += A is equivalent to C = C + A|
|-= (Subtract and Assignment)	|It subtracts the right operand from the left operand and assigns the result to the left operand.|	C -= A is equivalent to C = C - A|
|*= (Multiply and Assignment)|	It multiplies the right operand with the left operand and assigns the result to the left operand.|	C *= A is equivalent to C = C * A|
|/= (Divide and Assignment)|	It divides the left operand with the right operand and assigns the result to the left operand.	|


### Miscellaneous Operators
1. The negation operator (-)
```javascript
var x:number = 4 
var y = -x; 
console.log("value of x: ",x);   //outputs 4 
console.log("value of y: ",y);   //outputs -4
```
2. String Operators: Concatenation operator (+)
```javascript
var msg:string = "hello"+"world" 
console.log(msg)
```
3. Conditional Operator (?) (ternary operator)
```javascript
Test ? expr1 : expr2
```
* Test − refers to the conditional expression
* expr1 − value returned if the condition is true
* expr2 − value returned if the condition is false
```javascript
var num:number = -2;
var result = num > 0 ?"positive":"non-positive" ;
console.log(result);
let x: number = 10, y = 20;
x > y? console.log('x is greater than y.'): console.log('x is less than or equal to y.')
```
### Type Operators (unary operator)
```javascript
var num = 12; 
console.log(typeof num);   //output: number
```
### instanceof

### Decision-making structures

|S.No.	|Statement & Description|
|-------|-----------|
|1.|	if statement An ‘if’ statement consists of a Boolean expression followed by one or more statements.|
|2.|	if...else statement An ‘if’ statement can be followed by an optional ‘else’ statement, which executes when the Boolean expression is false.|
|3.|	else…if and nested if statements You can use one ‘if’ or ‘else if’ statement inside another ‘if’ or ‘else if’ statement(s).|
|4.|	switch statement A ‘switch’ statement allows a variable to be tested against a list of values.|

```javascript
let x: number = 10, y = 20;
if (x > y) 
{
 console.log('x is greater than y.');
} 
else if (x < y)
{
    console.log('x is less than y.'); //This will be executed
}
else if (x == y) 
{
    console.log('x is equal to y');
}

let day : number = 4;

switch (day) {
    case 0:
        console.log("It is a Sunday.");
        break;
    case 1:
        console.log("It is a Monday.");
        break;
    case 2:
        console.log("It is a Tuesday.");
        break;
    case 3:
        console.log("It is a Wednesday.");
        break;
    case 4:
        console.log("It is a Thursday.");
        break;
    case 5:
        console.log("It is a Friday.");
        break;
    case 6:
        console.log("It is a Saturday.");
        break;
    default:
        console.log("No such day exists!");
        break;
}

```
### for Loops
* for loop
* for..of loop
* for..in loop

```javascript
for (let i = 0; i < 3; i++) {
  console.log ("Block statement execution no." + i);
}

let arr = [10, 20, 30, 40];

for (var val of arr) {
  console.log(val); // prints values: 10, 20, 30, 40
}

let str = "Hello World";

for (var char of str) {
  console.log(char); // prints chars: H e l l o  W o r l d
}

let arr = [10, 20, 30, 40];

for (var index in arr) {
  console.log(index); // prints indexes: 0, 1, 2, 3
  console.log(arr[index]); // prints elements: 10, 20, 30, 40
}
```
### while Loop
```javascript
let i: number = 2;
while (i < 4) {
    console.log( "Block statement execution no." + i )
    i++;
}
```
### do..while loop
```javascript
let i: number = 2;
do {
    console.log("Block statement execution no." + i )
    i++;
} while ( i < 4)

```




