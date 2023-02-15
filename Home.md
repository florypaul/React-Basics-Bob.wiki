## JSX

1. Why do we need to `import React from "react"` in our files?
Because JSX syntax is defined in React. So to use JSX we need to import react

2. If I were to console.log(page) in index.js, what would show up?
will print in object for type=”h1” props”{children
JavaScript object 
3. What's wrong with this code:
```
const page = (
    <h1>Hello</h1>
    <p>This is my website!</p>
)
```
This is a 2-sibling element, we need a parent element either <div> or fragments.

4. What does it mean for something to be "declarative" instead of "imperative"?
Declarative is you just say the program what to accomplish and it will do everything by itself.
Imperative, you tell each and every step and the code will do it. Example const h1 = document.createElement(‘h1’) then h1.textContent() etc.
Declarative leaves fewer bugs in code
5. What does it mean for something to be "composable"?
I can create a small piece of UI and put them together to build my page

## React components:
1. What is a React component?
React component is a function that returns react elements, the JSX code (objects). It a small part or piece of reusable code. 

2. What's wrong with this code?
```
function myComponent() {
    return (
        <small>I'm tiny text!</small>
    )
}
```

It should Pascal case first letter capital 

3. What's wrong with this code?
```
function Header() {
    return (
        <header>
            <nav>
                <img src="./react-logo.png" width="40px" />
            </nav>
        </header>
    )
}

ReactDOM.render(Header(), document.getElementById("root"))
```

Instead of calling Header() function directly we can give it as a <Header/> tag

## Props
1. What do props help us accomplish?
Props are properties – which help us pass data from one component to another.
Just like we pass parameters to a function to make it reusable, same way props help make a component reusable.
2. How do you pass a prop into a component?
The way we pass attributes to a html element, similar way we can pass properties to a component 
Example - <Card title=”something” name=”something” />

3. Can I pass a custom prop (e.g. `blahblahblah={true}`) to a native
   DOM element? (e.g. <div blahblahblah={true}>) Why or why not?
   No, because the properties in HTML are predefined
4. How do I receive props in a component?
function Navbar(props) {
    return (
        <header>
            ...
        </header>
    )
}
By passing props word as a parameter to the function Navbar or by destructuring the property names directly in the function parameter place within curly braces
5. What data type is `props` when the component receives it?
An object
We access using . syntax props.title, props.name

## MAP()
1. What does the `.map()` array method do?
Map function takes in an array and It iterates through each and every element in an array, modify it and returns a new array on the same index as the previous array. 

2. What do we usually use `.map()` for in React?
To iterate through the array of objects/data, map over it and convert it into an array of JSX elements and display it on the page


3. Why is using `.map()` better than just creating the components
   manually by typing them out?
Less code and logic are already in map function. 
It makes our code more "self-sustaining" - not requiring additional changes whenever the data changes.

4. How to calculate rem in CSS
Divide pixel val by 16 example 20px/ 16 = 1.25 rem

## Props Vs State

1. How would you describe the concept of "state"?
A way for React to remember saved values from within a component.
This is similar to declaring variables from within a component,
with a few added bonuses (which we'll get to later)


2. When would you want to use props instead of state?
Anytime you want to pass data into a component so that
component can determine what will get displayed on the
screen.


3. When would you want to use state instead of props?
Anytime you want a component to maintain some values from
within the component. (And "remember" those values even
when React re-renders the component).


4. What does "immutable" mean? Are props immutable? Is state immutable?
Unchanging. Props are immutable. State is mutable.

## State
1. You have 2 options for what you can pass in to a
   state setter function (e.g. `setCount`). What are they?
   
Option 1. New value of state (setCount(42))
Option 2. Callback function - whatever the callback function 
   returns === new value of state


2. When would you want to pass the **first option** (from answer
   above) to the state setter function?
Whenever you don't need the previous value of state to determine
what the new value of state should be.


3. When would you want to pass the **second option** (from answer
   above) to the state setter function?
Whenever you DO need the previous value to determine the new value