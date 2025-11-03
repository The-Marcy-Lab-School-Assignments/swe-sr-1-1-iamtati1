# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

# What is a function in Js?

Hello there new programmer! Understanding the ***structure/backbone*** of a function is the foundation to writing code. Knowing what a function consists of can help you write code and later develop skills to tackle even more complex functions to become a better software engineer. When writing a function, it is important to use proper **syntax**, and understand the **language** of coding. Today we are learning JavaScript!

# Analogy
> First let's talk about what a function is.

**Definition of a Function** according to ***MDN***:
A function is a set of statements that performs a task or calculates a value. What makes a function a function is inputting and outputting ***specific*** values.

>(Mozilla Developer Network. (n.d.). *Functions*. MDN Web Docs. >Retrieved October 17, 2025, from https://developer.mozilla.org/en-US/>docs/Web/JavaScript/Guide/Functions
>)


**My Definition of a Function:** 

A function is a re-usable block of code that can help us perform tasks. They take in ***(inputs)*** & they ***(output)*** data. Functions can involve these javascript fundamentals:
>- Data Types & Variables (includes booleans, operators, integers, etc.)
>- String Methods & Conditional Statements
>- Loops
>- Objects
>- Arrays and so much more!

Meaning depending on what you want your function/code to do, you will implement these concepts into your work. 

 In some caes, there can be multiple functions to acheive a bigger program as long as they are organized in a way that the computer can read - chronological order (reading like a book). To visualize It's like small parts working together to acheive the bigger part. Anyways, lets just focus on one function itself.

# Explaining the parts of a function with an Analogy
You can think of a function as an engine of a running car:
>- **The Car It's Self**  === the entire program.
>- **The Engine** === the function(does a specific task) to make the car move.
>- **Car Keys** === calling or invoking function(starts the car).
>- **Fuel** === the input(parameters). This is the cvariable you are putting into the function.
>- **Exhaust** === output what you get out of the function when you have ran the code.

So to recap, a function is similar to an engine of a car. Functions are here to help us fulfill a purpose or perform a specific task. 

You input what it needs, it outputs back what you need. Then you have to call the function or else nothing will actually log onto the screen. Like a car, if the car doesn't have all the parts, gas, engine, exaust, it cannot run properly.

# Understanding function syntax.

Now that we have a better understanding of what a function is and when/how it's used, now let's discover the syntax of functions.
## The body of a function.
``` js
function name = (parameter) => {
    //body - code goes in here
    return
};
console.log();
```

## Body of a Function explained.
``` js 
const nameOfFunction = (years) => { // Give the function a name. Set it equal to the parameter. The function argument is inside of parenthesis. Make it an arrow function which we implement here at Marcy.
  if (num <= 10) { //Code body goes inside of brackets. 
return true; // return is different than console.log. It returns something, usually a string, true or false, or a value and so much more.
} else { // Meaning if the 1st condition isn't true, run the next statement.
  return false
 } // << Curly brackets are important syntax in functions.
}; //<< Semi-colons are also important. It's basically punctuation for each line of code.
// Call/Invoke your function here.
console.log(nameOfFunction); //Log to the console the name of the function inside the parameters. 

```

Read the single line comments explaining each part of the function. 

#### **Example of a more challening function:**

``` js 
const capitalizeWords = (sentence) => {
    let newSentence = "";
    for (let i = 0; i < sentence.length; i++) {
        if (i === 0) {
            newSentence += sentence[i].toUpperCase();
        }
        else if (sentence[i] === " ") {
            newSentence += " ";
            newSentence += sentence[i + 1].toUpperCase();
            i++;
        }
        else {
            newSentence += sentence[i];
        }
    }
    return newSentence;
}

capitalizeWords("hello world from javascript");
// → "Hello World From Javascript"

capitalizeWords("javaScript");
```

This code has many parts, if you break it down, it follows the structure of a function. Using what Iv'e presented, it's easy to take this baseline and apply it to any function you write. There's always resources online to help. For example I used MDN most commonly accessed by Software Engineers. Also available is Google there are many websites that have valuable information, as long as you cite your resources and don't copy from any source or any other person, everything should be fine. 

Overall, functions are essential in JavaScript because they allow us to organize code, reuse it, and make our programs more efficient. They’re like the engines of a car that keep our code running smoothly.
