Welcome to the ah-jarvis-frontend wiki!

### File structure
```
├── src
│   ├── styles
│   │   ├── css
│   │   │   ├── index.css
│   │   ├── scss
│   │   │   ├── index.scss
│   ├── components                 // Dumb components should go here -> they should be stand-alone components
│   │   ├── Home                   // All dumb components should have their own index.js and index.test.js files
│   │   │   ├── index.js           // Component logic
│   │   │   ├── index.test.js      // Component test
│   ├── containers                 // Smart components should go here -> should be stand-alones
│   │   ├── Signup                 // All containers should contain the files listed below
│   │   │   ├── actions.js         // To inform reducers that should be changed in the store
│   │   │   ├── constants.js       // To help avoid typos
│   │   │   ├── index.js           // Logic of the container goes here
│   │   │   ├── index.test.js      // Container tests
│   │   │   ├── reducer.js         // Responsible to change store state -> you should never mutate state
│   │   │   ├── validators.js      // All the necessary validations goes here.
│   ├── store
│   │   ├── configStore.js         // Store configurations
│   ├── index.test.js              // Tests for non-components/non-containers files
│   ├── index.js
│   ├── routes.js                  // All routes should be registered here
│   └── rootReducer.js             // All reducers should be registered here
└── 

```

### Materialize DOM events example (Dropdown)

```js
import React, { Component } from 'react'
import M from 'materialize-css';

export default class Dropdown extends Component {
  componentDidMount() {
    const el = document.querySelectorAll('.dropdown-trigger');
    M.Dropdown.init(el);
  }
  render() {
    return (
      <div>
         <a className='dropdown-trigger btn' href='!#' data-target='dropdown1'>Drop Me!</a>
         
         <ul id='dropdown1' class='dropdown-content'>
           <li><a href="#!">one</a></li>
           <li><a href="#!">two</a></li>
          <li class="divider" tabindex="-1"></li>
          <li><a href="#!">three</a></li>
         </ul>
      </div>
    );
  }
};
```