glot.io!

developer tools!

favorite text editor!

repl.it!

Most important topics for any software developer / engineer. Around for a long time and make you truly a better developer. So important! Better developer and engineer. Big places know this like google, amazon, etc. Don't know this topic don't make it pass screening interviews.

Distinguish good code from great code. To become A GREat developer. see this topic in data structures and algorithms.

Big O asymptotic analysis!how well a problem is solved! talk about big o what it is how we define it. distringuish good code from bad code good code from great code. build solid foundation because of how relevant it is in relationship to data structures and algorithms.

What is good code? Readable; Scalable

### Big O notations allows us to measure our code... how well it may scale!

* This idea of scalable code...Big O!
Say we want to bake a cake. A good and bad way of baking a cake. Give instructions to the recipe and hopefully it gets along with the kitchen to make a good cake. We have instructions given through code and instructions given through computer give instructions code to turn off the light for example. many ingredients recipes and instructions. use repl.it!

`const nemo = ['nemo'];

function findNemo(array) {
for (let i = 0; i < array.length; i++) {
if (array[i] === 'nemo') {
console.log('Found NEMO!');
}}}
findNemo(nemo)`

## Big O and Scalability!

measure performance of function! javascript has a good way to measure how long it takes this function to run!

let t0 = performance.now(); performance is built into the browser. after loop another timer let t1 = performance.now();
console.log('Call to find Nemo took' + (t1-t0) + 'milliseconds')

in JavaScript we can create a massive array const large = new Array(100).fill('nemo');
Many factors: what programming language you're using, how many other applications you're running on your device, the performance specs of your device. Who has better code? how to measure in terms of efficiency what is good and bad code and what code scales? compare two algorithms/ functions using big o and see which one is better.

## Big O and Scalability
When we grow bigger with our input, how does
algorithmic efficiency.
When we talk about Big O and Scalability of code we simply mean, when we grow bigger and bigger with our input, how much does the algorithm or function slow down, if the list of characters / elements like characters in finding nemo in our array.as that increases, how many more operations do we need to do? this is called algorithmic efficiency. big o allows us to explain this concept. number of elements/ inputs increases we see number of operations or things we do in the loop increases!when we talk about big o and scalability of code... when we grow bigger and bigger without input how much does it slow down? less or slower it slows down the better it is!!!!! we can calculate how many operations a computer will perform. Big O concerns how many steps we take in a function! amazing.

## O(n) Linear Time
WE learned our very first big o notation for finding nemo! it's O(n)!!!! Big O of n it takes linear time to find nemo! this N can be anything. fish hi etc. arbitrary letter. big O depends on the number of inputs, the number of fish!number of operations increase linearly with the number of inputs/elements! 

Wha tif we had a compression algorithm? 

## O(1) Constant time

* Regardless of how many elements, the number of operations remains constant at 1.

* EACH TIME a function can run two operations. technically can run O(2) O of 2. If three operations considered O(3) but still a flat line. Constant time.

* We round down to saying O(1) in terms of scalablility, considered constant time. Excellent
* We love O(1) Predictability is great.

## Exercise: Big O Calculation

* some ppl say assignment, you shouldn't count towards big O, some say you should.
* Loops are linear time
* let stranger = true; // is another random variable assignment here.
`function funChallenge(input){let a =10 //O(1) a = 50 + 3 //O(1) for (let i = 0; i < input.length; i++){ //O(n) anotherFunction(); //O(n) let stranger = true; // O(n) a++; //O(n)} return a; //O(1)} funChallenge() 3 + n + n + n + n => BIG O(3+ 4n)`
* Unlikely to calculate Big O step by step like here. Soon you will see an easier way to do this that is more practical. And more deeply then just writing the code. This simplifies to just O(n)

## Big O Calculation 2

* LOOPS ARE LINEAR TIME, VARIABLE ASSIGNMENT IS CONSTANT TIME.
* BIG O(4 + 5n) we have 4 constant times and 5 things we are doing n times.

## Simplifying Big O

* Good to understand how Big O gets calculated
* But you can just follow a set of rules!
* When we talk about Big O in interviews you will give one of these answers!
  * O(n!), O(2^n), O(n^2), O(n log n), O(n), O(log n), O(1)
* Rule Book:
  * Rule 1: Worst Case
  * Rule 2: Remove Constants
  * Rule 3: Different terms for inputs
  * Rule 4: Drop Non Dominants

### Big O Rule 1 (Worst Case)
* In JavaScript we can have a special line of code afterwards "break"!
* This code has been made more efficient so it will not loop through every element in an array.
* Big O only cares about the worst case. Say.. Nemo is at the very end. Still going to run 10 times versus 4 or 1.
* 10 loops. Still Big O(n)
* Always care about the worst case scenario. When we talk about scalability we have to consider this always! In the grand scheme of things since we can't be certain what the input is we can only assume this is Big O(n) which is linear time.
* Big O doesn't care, even if function is made more efficient with a break before end of loop.

### Big O Rule 2 (Remove Constants)
* Math.floor will help get a whole number. i.e. var middleIndex = Math.floor(items.length / 2)
* O(1 + n/2 + 100) takes into consideration the Big O for each step. So this would simplify to just O(n)
* Doesn't matter, just drop the constants.
* A function can have two separate steps which is to O(n) which would equate to O(2n) but it doesn't matter since we drop the constants. So it really just becomes O(n).
* We don't care how steep the line is just how the line moves as our inputs increase.
* with a x (element) and y (operations) graph.

### Big O Rule 3 (Different terms for inputs)
* Trickiest part of an interview until you understand this rule.
* O(a + b) when you have two different inputs even when they are looping one after another
* What about a nested loop????

### O(n^2)
* i.e. Log all pairs of array
* const boxes = [1,2,3,4,5] function logAllPairsOfArray(array){for (let i = 0; i < array.length; i++){for (let j = 0; j < array.length; j++){console.log(array[i], array[j])}}} logAllPairsOfArray(boxes)
* When you see nested loops you use multiplication instead of addition!
* So O(n * n) => O(n^2) this is quadratic time, number of operations will increase quadratically as elements increase!
* It's really slow. number of operations will increase significantly!
* Try to make it faster to having a lower Big O complexity.
* O(a * b) This is rule number three if you have different arrays when we don't know the lens.
* For one after the other indentation you add, anything that happens with indentation that is nested you multiply!
* Different inputs should have different variables

### Big O Rule 4 (Drop Non Dominants)
* for loop has O(n) another for loop will add + this one has two for loops nested so n^2
* drop non dominant terms! O(n + n^2) => O(n^2)
* WE care about the most dominant term.
* three nested loops or more is usually a really bad idea... probably a better way. Non-efficient. Slow running programming.

### Big O Cheat Sheet
* A few unmentioned will come up when we discuss data structures and algorithms:
  * O(log N) - Logarithmic - usually searching algorithms have log(n) if they are sorted (Binary search)
  * O(n*log(n)) Log Linear - Sorting operations usually
  * O(2^N) Exponential - recursive algorithms that solve a problem of size N
  * O(n!) - you are adding a loop for every element!
* Iterating through half a collection is still O(n)
* Two separate collections: O(a * b)
* What can cause time in a function
  * Operations (+, -, *, /)
  * Comparisons ( <, >, ==)
  * Looping (for, while)
  * Outside Function call (function()) => a function inside of a function
* Rule Book
  * Always worst Case
  * Remove Constants
  * Different inputs should have different variables. O(a+b). A and B arrays nested would be O(a*b); + for steps in order, * for nested steps
  * Drop Non-dominant terms; most dominant term is gonna be the most important thing affecting your code in terms of Big O.
* What causes Space complexity?
  * Variables
  * Data Structures
  * Function Call
  * Allocations