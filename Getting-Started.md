1. Including Redux

Ensure the script is placed in the body below the container so that redux can bind to it.

```html
<body>
<div id="any id for your game window"></div>
<script src="./path/to/Redux.js" type="module"></script>
</body>
```

2. WorkSpace Structure

This is an example project folder for working with redux

```
├── /src
│   ├── Redux.js
│   └── init.js
|   └── scenes
|       └── startmenu.js
|   └── views
|     └── start.html
├── /
└── index.html
```

3. Creating our first scene

Redux uses scenes to manage game state - scenes also handle our input and help keep code clean!

```js
//startmenu.js

import { Scene } from '../src/Redux.js'
import { Engine } from '../src/init.js'

class StartMenu extends Scene{
   constructor(engine){
     super(engine)
     
   }

  startLogic() {
       // this is fired when the scene is started
  }

  updateCallback(entities) {
      console.log(entities);
   }

   uiLogic() {
       // this is where we apply ui to our scene or set ui specific logic
   }

   inputHandler() {
    // apply  input logic here
   }
}

Engine.addScene(Startmenu)
```
 
 
