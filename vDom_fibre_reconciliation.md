### we are learning what about the `.createRoot`

- behind the scene It makes the DOM like structure 
- and then it compare with main DOM
- and updates whatever changed in the UI
- in Virtual Dom you can track or trace in the tree like sturcture and wherever the changes are made that will with new one

# React Fiber Architecture
- react usage fiber algorithm to update the UI elements 
- goal of react fiber is to improve the animation , layout , gestures
- dont need  to cover all dom tree but only change the what is available for the updation
- feature : ability to pause, abort and it has the ability to assign the priority to diffrent types of update 

## Reconciliation:
- it is algorithm which reconsiders (recursive algorithm) what to update and what to not
- `The algorithm React uses to diff one tree with another to determine which parts need to be changed.` that tree is created by the createRoot
#### update
- A change in the data used to render a React app. Usually the result of `setState`. Eventually results in a re-render.

- `Reconciliation is the algorithm behind what is popularly understood as the "virtual DOM."`

#### It works like
- when you render a react application 
- the tree of nodes are generated and saved in memory
- and this tree goes to rendering enviroment
- in the case of a browser application, it's translated to a set of DOM operations. When the app is updated (usually via setState), a new tree is generated. The new tree is diffed with the previous tree to compute which operations are needed to update the rendered app.
- "Different components → React replaces
- If you change from one component type to another (like from <Header /> to <Footer />), React doesn't compare their old and new trees.
- It just throws away the old one and builds a new one.

- Lists → React needs keys
- When you make a list of items (like a list of <li>), React needs a key for each item.
- Keys help React know which item changed, added, or removed without - re-rendering everything."

# Fiber
### primary goal of Fiber is to enable React to take advantage of scheduling. Specifically, we need to be able to
- pause work and come back to it later.
- assign priority to different types of work.
- reuse previously completed work.
- abort work if it's no longer needed.



