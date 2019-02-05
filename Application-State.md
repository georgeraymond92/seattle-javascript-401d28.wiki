## Application State  And Redux

Redux is a predictable state container for JavaScript apps.It helps you write applications that behave consistently. State is read-only: The only way to change the state is to emit an action, an object describing what happened.


#### How It Works
Redux Is used to manage global state and actions to alter the state. This state is stored in what is called a store. The store is accessible by the use of reducers. A reducer is something that passes all of these properties to given locations in your app once you make a connection.

#### Simple Reducer:
```javascript
let initialState = { name: 'George Sample' };

export default (state = initialState, action) => {
  let {type,payload} = action;
  switch(type) {
    case 'CHANGE':
    return{ ...state, name: payload}
    return state;
    case 'RESET':
      return initialState;
    default:
      return state;
  }
};
```

#### Methods to trigger the reducer:
```javascript
export const changeName = payload => {
  return {
    type: 'CHANGE',
    payload: payload,
  };
};
export const resetName = () => {
  return {
    type: 'RESET',
  };
};
```
