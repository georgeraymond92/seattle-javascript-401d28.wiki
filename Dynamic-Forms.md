## Forms

Forms are used for nearly everything in the web. Forms are how we interact with the user, allowing them to provide information to our app. Developers rely on forms for everything: securely logging in the user, searching and filtering the product list, booking a product, and building a cart, etc. 

##### Example of an Uncontrolled Form:
```javascript
 class NameForm extends Component {
  constructor(props) {
    super(props);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleSubmit(e) {
    alert('The value is: ' + this.input.value);
    e.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" ref={(input) => this.input = input} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
```

##### Reducers Store and Actions Lifecycle:
the Action Is trigger on the component by the users input. The action is then picked up by the dispatcher that will essentially emit an event. This "event" is heard by the Reducer and the reducer then is capable of updating state. The new state is then made available to the component with a connection to the store.

