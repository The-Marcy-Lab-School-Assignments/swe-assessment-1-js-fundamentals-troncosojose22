# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

### Question 1
```js
const react = (isReuben) => {
  if (isReuben) {
    let currentStatus = 'Everything is just fine';
  } else {
    let currentStatus = 'Time to panic.'
  }
  
  console.log(currentStatus); // reference error
}

react(true);
```
In the code shown above we would get a reference error, because we are initializing our variable currentStatus inside the `if` and `else` block scope. This makes the variable not reachable in other parts of the function. To fix this we could initialize the variable `currentStatus` before our `if` statement in order to change its scope to the whole function, and then reassign its value depending on the outcome of our `if/else` statement.

### Question 2

```js
let bestPlayer = { name: "Lebron James" };
let theGOAT = bestPlayer;
bestPlayer.name = "Michael Jordan";
console.log(theGOAT.name);
```
In the code block above, the string **'Michael Jordan'** will be logged to the console. This is because on line number 2, when we assign the variable `bestPlayer` to the `theGOAT` we are only passing the reference to the object inside of it, not the actual value. So any changes made to the object referenced in `bestPlayer` will also change `theGOAT`, and that's what is happening on line 3, we are reassigning the value of `bestPlayer.name` to **'Michael Jordan'**.
### Question 3
```js
const theHustler = 'Laisha';

const shoutOut = () => {
  const theHustler = 'Paul';
  console.log(`${theHustler} is the hardest working person in the room.`);
}

shoutOut();
console.log(`${theHustler} is also the hardest working person in the room.`);
```
In the code shown above, two strings will be logged out to the console, the first one comes from our function call `shoutout()` and it will log **"Paul is the hardest working person in the room."**, and the second comes from the `console.log()` on the last line of code, and it will log: **"Laisha is also the hardest working person in the room."**

 This is because when we reassign the variable `theHustler` to *'Paul'* on line 4, we are doing it inside the scope of the function `shoutout`, this doesn't affect our global scope variable `theHustler` that was initialized on line 1.
### Question 4
The purpose of rest parameters is to allow a function to take an indefinite number of arguments as an array. In order to create a rest parameter we have to prefix the function's last parameter with `...`, this will cause the remaining parameters to be placed inside an array.

We can see this illustrated in the following function:

```js
const sum = (...nums) => {
    let sum = 0;
    for (let i = 0; i < nums.length; i++) {
        sum += nums[i];
    }
    return sum;
}

sum(1, 2, 10); // 13
sum(5); // 5
sum(100, 200, 800, 1, 1, 1); // 1103;
```
In the code shown above, we can see that `nums` is being used as a rest parameter, so we can treat all the arguments as an array and iterate over all of its elements to sum them all up.
### Question 5
We can think of scope as the range or space in which our variables are able to be executed. If a variable has not been declared in the current scope it won't be available for use. 

You can think of scope as the different places in a house! Even if there is multiple people living in this house, everyone has things that belong only to them and that are usually stored in their own rooms. So if the house is our global scope that holds our code, the people living in this house are like smaller blocks of code that hold their own scope, and own their own private things that only they can access.

An example of scope would look like this:
```js
const potato = "I love potatoes";

const noTomatoYesPotato = () => {
    const tomato = "I don't like tomatoes";
    console.log(tomato);
    console.log(potato); // This would work since our potato variable has global scope
}

noTomatoYesPotato();
console.log(tomato); // This would cause an error
```
In the code above we can see a global variable called `potato`, a function called `noTomatoYesPotato` and inside this function a variable called `tomato`. Inside our function we are logging to the console both `tomato` and `potato`, this would work fine since both variables are reachable in the scope of the function. In the last line of code we are trying to log the variable `tomato` outside of the scope in which it was initialized, this would give us a reference error and crash our program.
### Question 6
Modules are files used to break down big projects or programs into smaller pieces, in order to achieve separation of concerns. These modules can then be imported and be used in other parts of your program. 

The benefits of using modules comes from being able to separate big programs into smaller more readable files. Having multiple modules containing functions that work together instead of one big main file containing all functions achieves this.

In order to import and export modules we would do the following:

```js
// Exporting example
// Inside a module called doing-stuff.js
const doingStuff = () => {
    console.log('This function is doing something very important');
}
// Exporting the doingStuff function as our default export
module.export = doingStuff;
```

```js
// Importing example
// Inside our main.js file

const doingStuff = require("/doing-stuff.js")

doingStuff(); // output 'This function is doing something very important'
```

Here we can see how we are able to create a function in a file called `doing-stuff.js` and import our function `doingStuff` as a default export, this means that it is the only function being exported from this file, if we wanted to export multiple functions we could use an object instead.

On the second example we can see how to import this said function to a file called `main.js`, using `require()` with our exporting file as input, and assigning this to our variable that will be holding our default export.
### Question 7
```js
const removeLastPurely = (arr) => {
  const arrCopy = [...arr];
  arrCopy.pop();
  return arrCopy;
}

const fruits = ['apple', 'banana', 'cherry', 'date'];
const fruitsMinusOne = removeLastFrom(fruits);
```
After the code shown above is run, the array `fruits` will hold the values `['apple', 'banana', 'cherry', 'date']`, and the array `fruitsMinusOne` will hold all the same values as `fruits` except for the last element which was removed.

If we didn't make a copy of the array inside of our function, we would just be assigning the reference of the existing array to a new variable, which would then alter the first array making it an impure function. 

Mutating the original array could cause unintended problems, if this array was being used somewhere else in our code and we mutated it by accident our whole program could crash.

### Question 8

I would represent each individual item in my shopping cart using as objects, since my item needs to have multiple properties like the name of the item, how many units I'm buying, color etc.

To represent my shopping cart I would use an array, since my individual items would be represented as objects with properties within them already. An array would make it easy to iterate over my items and see how many different items I have.

```js
const shoppingCart = [
    {   itemId: 123,
        itemName: 'smart TV',
        quantity: 2,
        price: '$1000'
    },
    {   itemId: 456,
        itemName: 'labubu',
        quantity: 45,
        price: '50'
    },
    {
        itemId: 789,
        itemName: 'dog food',
        quantity: 1,
        price: '$30'
    }
]
```