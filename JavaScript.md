
# Introduction
JavaScript's history is akin to the background of a downie: it should have never seen the light of day, yet its creators were too stupid to abort it. Even its fucking name is a joke: JavaScript has nothing to do with Java and the only reason it was named as such was because some cunt at Netscape thought it'd be a great advertising move. Proving once again that the world has a massive hard on for flashy retards, this abomination somehow went on to become THE client-side web scripting language. To be fair, it's nowhere near as bad as PHP, but that's like saying eating shit isn't as bad as eating diarrhea.
Now, you could call me a bitter ass cunt, and you might as well be right, but trust me, this language is fucked up big time, and I'll show you a few examples to prove it:

## 1.  The "==" and "===" equality comparison operators
You know the sane "==" equality comparison operator from decent programming languages such as C# or Java? Yeah, it might take some time to wrap your head around the "comparing values" and "comparing references" concepts, but that's a walk
in the park compared to the craziness of "==".
You see, instead of using some well-defined concepts for comparison, the "==" operator does some arcane conversions beforehand(it'd take a large wall of text to explain all of them, check out http://www.ecma-international.org/ecma-262/5.1/#sec-11.9.3 if you have suicidal tendencies), resulting in the following expressions all returning true:
 true == 1
 true == "1"
"1,6" == [1, 6] // Seriously, what the fuck, man.
Protip: In order not to look like a retard by actually creating a new HTML page and typing your JS shit there, you can type all the crap above in the JS interpreter console of most modern browsers by opening the browser(no shit, Sherlock), pressing F12 and selecting the "Console" tab.
As a rule of thumb, ALWAYS USE "===" FOR COMPARISONS. ALWAYS USE "===" FOR COMPARISONS. WHOM DO YOU ALWAYS USE FOR COMPARISONS? YEAH, THAT'S RIGHT, "==="! Seriously, it works like the "==" in a normal language and will
drastically reduce the number of bugs in your code.

## 2. Batshit insane syntax
Wanna see a cool trick? In JavaScript, the following expression is equal to 1:
+!+[]
Knowing cool tricks is awesome if you're a clown, and/or some sort of pedophile trying to impress a child, but you're a programmer, and something like that has no place in a serious language.
But how does it really work?
The JavaScript spec is a wild thing. Basically +[] converts the empty array to its numeric counterpart(why the fuck does such a counterpart even exist) 0. !+[] becomes !0, which is expanded to !false, which evaluates to true. Once again +!+[]
becomes +true and the "+" converts it to the numeric value, which is 1.

## 3. Object Oriented Programming? More like Object Disoriented Programming
This is when you might disagree with me and call the prototype-oriented approach of JavaScript different instead of bad. Well, a penile object attached to your chair makes it pretty different too, but that doesn't mean it's good. If it was that great, they wouldn't be adding class constructs as syntactic sugar in ES6.

**Why should you learn it?**
The same reason you're rotting away in that chair and grinding a third of your day away by typing incomprehensible shit on a keyboard instead of dating some cute chick(or man, because who am I to question your sexuality). You have to. It's ugly,
outdated and sometimes downright crazy, but there's no easy way out(put the gun down, buddy, we ain't done with you). At best, the alternatives(CoffeeScript and the like) all compile to JS, and not knowing its basics puts you at a major disadvantage.

# Basics

First of all, you have to understand that there are several implementations of JavaScript available. The most important are:
## 1. JavaScript browser engines
- this is the JavaScript that runs on the client side(your browser) of the web and programs the behaviour of web pages. It can be implemented in your web pages in several ways, such as:
1. ** `<script src="*source*"></script> `**
This method allows you to reference an external JS
resource through a URL. The script is executed from the top to the bottom when the HTML parser reaches it. Don't give me a dumb look, you have no idea how many people seem to have a problem grasping that concept. Don't try to be a clever cunt by mentioning onload events, either, because the above still applies.
2. ** `<script>*code*</script> `**
Same as above, but the code is written locally, directly in the code of the webpage.
3. ** Dynamically in the DOM** 
This method uses a JS script to inject a <script> element dynamically in the DOM. It's what Google Analytics API does, and you'll probably never use it, but it's good to know how it works anyway.
4. ** On event attributes of the elements in your webpage** 
For example, **`<button onclick="alert('Yay')">Button</button>`**. I'm only introducing this to you because it's still used in web sites older than your grandma. Don't use it yourself.
## 2. Node.JS 
- basically, server-side JavaScript. 
The idea behind it is pretty clever: functions that are called when certain things happen. In other words, events. Unfortunately, to write clear, modular and testable JS requires advanced knowledge of the language. If
you don't trust me, trust your own brain when you gaze upon the clusterfuck you've written.

Now that you know where you can actually use JS, let's learn a few things about the language itself.
## 1. Variable declaration 
I seriously hope you know what a variable is. Good. JavaScript is a dynamically typed language which, in layman's terms, means that you can store anything into anything. You can declare a variable with var keyword.
_Example:_
_var data = 1;_
_data = "Now it's a string";_
_data = new GiantClock(15, 30) //A convenient GiantClock to satisfy your timely needs with a constructor that takes two arguments: hour and minute._

Don't confuse this var with the one in C# because they have nothing in common.
Before I continue, let me introduce scoping. Scoping is...ugh, it's basically where the declaration of your variable is valid in your code. Outside that scope, any variables within it are no longer accessible.
Most modern programming languages have block scope, but JS has function scope(I didn't lie when I said that this language was fucked up). What does that mean? We can basically define two types of variables:
1. **Global variables** are the variables not declared in any function. These are attached to the global object(the window object for the client-side JS, and I frankly have no fucking clue about how it works in Node.JS). These are visible in all
functions and scripts in your current object.
2. **Local variables** are the variables declared in the body of a function. These are attached to the function object(yes, all functions are objects in JS, and first-class at that, which is quite a powerful thing). Moreover, the declarations are all moved(hoisted if you want to sound smart) to the top of the function. Don't believe me?
Type _var t = function(){ q = 4; var q; console.log(q); }; t();_ in a JS console. It won't give you an error, or anything, and will actually print 4.
Now, if you type, `_var t = function(){ q = 4; var q = 3; console.log(q); }; t();_` it will print 3. I did say declaration, not initialization, didn't I?
The lifetime of local variables is: first, the variable is created and once the function exits, the variable is collected. Shit easy, right? Well, combined with the fact that functions are first-class(as in you can do anything with them, including declaring functions within other functions, passing them as arguments, returning them as values of another function, storing them in objects, etc), this concept creates what those glass-wearing CS nerds call closures.
_Example of a closure:_
`_function makeAdder(x) {_`
 `_return function(y) {_`
 `_return x + y;_`
 `_};_`
`_};_`
`_var addFive = makeAdder(5);_`
`_addFive(6);_`
`_//11_`
`_addFive(7);_`
`_//12_`
Truth be told, this code is quite hard to understand if you haven't worked with JS before, so let me explain it to you: when you call makeAdder(5), you basically trap the x = 5 within it, and return the second function. The x within the second function in the addFive context is forever bound to 5, and calling _addFive(anyNumber)_ will basically call _function(anyNumber){ return 5 + anyNumber; }_.
You should experiment with these things, because they're fairly cool, I guess.
An important thing to keep in mind in JS is not to pollute the global namespace(the window object) with useless crap, as in don't declare global variables unless you have to. You'll thank me later. To simply this, let me introduce you the concept of self-executing anonymous functions.
The syntax is:
`_(function(){_`
`_//Code goes here_`
`_})();_`

## 2. Data types
The code in the function is executed immediately, and thanks to the function scope any
variables are local and not exposed to the global namespace.
JavaScript has the following data types:
• String - A string of text enclosed in simple or double quotes.
• Number - A number. JS doesn't distinguish between singed and unsigned integer types, or even between integers and floating point decimals, which fucking sucks. Like, methhead whore level of sucking, forcing people to implement crazy shit such as the following functions to check if numbers are integers or floats:
`_function isFloat(n) {_`
 `_return n === +n && n !== (n|0); // Typical fucking..._`
`_}_`
`_function isInteger(n) {_`
 `_return n === +n && n === (n|0); //..JS code_`
`_}_`
• Boolean - true or false, without quotes
• Array - a data structure defined as _[value1, value2, value3, ...]_
• Object - Everything, including the data types above, but custom ones are defined as _{ 'key1': value1, 'key2': value2, 'key3': value3 }_
The values above can be anything(including functions, keep this in mind!).

The operators, control flows, loops, etc. are similar to the ones in C-looking languages, but with their own twisted quirks that will drive you bananas(check https://developer.mozilla.org/enUS/docs/Web/JavaScript/Guide/Expressions_and_Operators for more info).

In the next chapter, I'm going to introduce some object-oriented JS concepts, as well as more info about objects, arrays and, finally, what is and how you manipulate the DOM(that's what you use JS for anyway), events and callbacks, and some jQuery stuff.

The most important thing about learning JS is to understand the basic data types and how
variables and functions work. This is a very high-level language where functions can be called
normally but also behave like objects with their own properties which might be anything, from
objects to other functions. Functions themselves can return other functions, arrays can
contain functions, and all that crap. It's a way of programming far more abstract than what
you're used to in C# and Java, and exercises are vital.
Inglourious Basterds. Watch it.
↓ ÜBERRASCHUNG ↓ 