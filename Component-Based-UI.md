# Component Based UI

A Basic 'Hello World' can be achieved in react with a small amount of code
```javascript
ReactDOM.render(
<h1>Hello World</h1>
document.getElementById('root')
);
```

### JSX
JSX is markup written in javascript. The syntax is meant to resemble standard HTML like developers might already be used to. Even thought the syntax may look much like HTML JSX is in fact javascript. The language actually writes the markup every time using native vanilla javascript methods.

### Rendering Elements

Rendering elements in react is done by appending to a "div" with a "root" class. You will frequently see something like this on the index.html:
```javascript
<div class="root"><div>
```
This container is always left empty and serves as the canvas for all of your react components. 
