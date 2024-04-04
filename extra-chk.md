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

It should Pascal case first letter capital – MyComponent()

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

Props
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
5. Ternary operators &&
{ isShow && <p> show me </p>} – how add works is if first condition is false then it skips the second condition 
6. Ternary operator && using array
const [messages, setMessages] = useState([msg1, msg2]);
{
	messages.length > 0 && <p> messages.length are unread </p>
}
{
                messages.length === 0 ?
                <h1>You're all caught up!</h1> :
                <h1>You have {messages.length} unread messages</h1>
            }

const [messages, setMessages] = React.useState(["a"])
    return (
        <div>
            {
                messages.length === 0 ?
                <h1>You're all caught up!</h1> :
                <h1>You have {messages.length} unread {messages.length > 1 ? "messages" : "message"}</h1>            }
        </div>
    )
1. What is "conditional rendering"?
When we want to display only sometimes something on the page
based on a condition of some sort

2. When would you use &&?
When you want to either display something or NOT display it based on a condition 
We put the condition to the left of the && operator and if the condition is truthy then the JSX code to the right of the && operator will be displayed or not get displayed based on the condition.

3. When would you use a ternary?
When you need to decide which thing among 2 options to display
never trying nesting ternary operators, use switch statements or if,else

4. What if you need to decide between greater than 2 options on
   what to display?
Use an `if...else if... else` conditional or a `switch` statement.

*** && and ternary can be used inline inside the return () statement but switch and if,else should be given outside the return statement and then call the output variable inside return.
function App() {
    let someVar
    if () {
        someVar = <SomeJSX />
    } else if() {
        ...
    } else {
        ...
    }
    return (
        <div>{someVar}</div>
    )
}

Forms
1. In a vanilla JS app, at what point in the form submission
   process do you gather all the data from the filled-out form?
	Right before the form is submitted.


2. In a React app, when do you gather all the data from
   the filled-out form?
	As the form is being filled out. The data is all held in local state.(useState function setFormData)


3. Which attribute in the form elements (value, name, onChange, etc.)
   should match the property name being held in state for that input?
	`name` property.


4. What's different about saving the data from a checkbox element
   vs. other form elements?
	A checkbox uses the `checked` property to determine what should
be saved in state. Other form elements use the `value` property instead.


5. How do you watch for a form submit? How can you trigger
   a form submit?
- Can watch for the submit with an onSubmit handler on the `form` element.
- Can trigger the form submit with a button click.
(Note React we don’t have to necessarily use <input type=”submit”/> to add a button
We can simply include a button tag, as in React if we add a button tag inside a <form> tag, react will treat this button as type submit. All we need to do is add onSubmit={onHandleSubmit} method in the <form> tag 
<button>Submit</button>

In setFormData we can either use return key word or use explicit return
	Return keyword
setFormData(prevState => {
	return{
		…prevState,
		[name] = value
	}
})


	Explicit return 
setFormData(prevState => ({

}))

useEffect()
https://reactjs.org/docs/hooks-effect.html 
https://overreacted.io/a-complete-guide-to-useeffect/ 

1. What is a "side effect" in React? What are some examples?

Side effect is something which we are trying to do outside of Reacts ecosystem

Examples are:
1.	External API calls using fetch or axios.
2.	Subscriptions (chat) using web sockets.
3.	Local storage
4.	Two states when you want to keep in sync with each other 

2. What is NOT a "side effect" in React? Examples?
    - Anything that react is in charge of. 
- Maintaining state, keeping the UI in sync with the data, render DOM elements


3. When does React run your useEffect function? When does it NOT run
   the effect function?
  - After rendering the component for the first time. 
- On every re-render of the component (assuming no dependencies array)
- When the dependency [] is given without any state variable, if a state variable is given then useEffect is called every time the state value changes.


4. How would you explain what the "dependencies array" is?
- Second parameter to the useEffect function
- A way for React to know whether it should re-run the effect function

const [allMemes, setAllMemes] = React.useState([])
    
    /**
    useEffect takes a function as its parameter. If that function
    returns something, it needs to be a cleanup function. Otherwise,
    it should return nothing. If we make it an async function, it
    automatically retuns a promise instead of a function or nothing.
    Therefore, if you want to use async operations inside of useEffect,
    you need to define the function separately inside of the callback
    function, as seen below:
    */
    
    React.useEffect(() => {
        async function getMemes() {
            const res = await fetch("https://api.imgflip.com/get_memes")
            const data = await res.json()
            setAllMemes(data.data.memes)
        }
        getMemes()

return () => {
            
        }
    }, [])
