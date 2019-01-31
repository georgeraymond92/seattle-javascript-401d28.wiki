# Props and State

#### Props
Props are the data that is passed around in react. When you use props you are declaring that the content is going to be mutable. The props can be passed in and parsed accordingly.
```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```
#### State
State is a property of the component class to add essentially meta data to the component. The state can be changed and effect the way that the component is displayed.
```javascript
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```

