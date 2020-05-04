glot.io!

developer tools!

favorite text editor!

repl.it!

Most important topics for any software developer / engineer. Around for a long time and make you truly a better developer. So important! Better developer and engineer. Big places know this like google, amazon, etc. Don't know this topic don't make it pass screening interviews.

Distinguish good code from great code. To become A GREat developer. see this topic in data structures and algorithms.

Big O asymptotic analysis!how well a problem is solved! talk about big o what it is how we define it. distringuish good code from bad code good code from great code. build solid foundation because of how relevant it is in relationship to data structures and algorithms.

What is good code? Readable; Scalable

Big O notations allows us to measure our code... how well it may scale!

This idea of scalable code...Big O!
Say we want to bake a cake. A good and bad way of baking a cake. Give instructions to the recipe and hopefully it gets along with the kitchen to make a good cake. We have instructions given through code and instructions given through computer give instructions code to turn off the light for example. many ingredients recipes and instructions. use repl.it!

`const nemo = ['nemo'];

function findNemo(array) {
for (let i = 0; i < array.length; i++) {
if (array[i] === 'nemo') {
console.log('Found NEMO!');
}}}
findNemo(nemo)`

Big O and Scalability!

measure performance of function! javascript has a good way to measure how long it takes this function to run!

let t0 = performance.now(); performance is built into the browser. after loop another timer let t1 = performance.now();
console.log('Call to fnid Nemo took' + (t1-t0) + 'milliseconds')

in js we can create a massive array const large = new Array(100).fill('nemo');
Many factors: what programmming language you're using, how many other applications your running on your device, the performance specs of your device. Who has better code? how to measure in terms of efficiency what is good and bad code and what code scales? compare two algorithms/ functions using big o and see which one is better.

## Big O and Scalability
When we grow bigger with our input, how does
algorithmic efficiency.
When we talk about Big O and Scalability of code we simply mean, when we grow bigger and bigger with our input, how much does the algo or function slow down, if the list of characters / elements like characters in finding nemo in our array.as that increases, how many more operations do we need to do? this is called algorithmic efficiency. big o allows us to explain this concept. number of elments/ inputs increases we see number of operations or things we do in the loop increases!when we talk about big o and scalability of code... when we grow bigger and bigger withour input how much does it slow down? less or slower it slows down the better it is!!!!! we can calculate ohw many operations a computer will perform. Big O concerns how many steps we take in a function! amazing.

## O(n)
WE learned our very first big o notatoin for finding nemo! it's O(n)!!!! Big O of n it takes linerar time to find nemo! this N can be anything. fish hi etc. arbitrary letter. big O depends on the number of inputs, the number of fish!number of operations increase linearly with the number of inputs/elements! 

Wha tif we had a compression algorithm? 