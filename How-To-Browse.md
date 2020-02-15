* Design Type: Atomic design.   
* Static Type Checker: Typescript.  
* CSS Framework: styled-components.  
* Every component is built ourselves. 

* ### Every component is built and present inside components folder.
* Bare minimum components like input, text, image, flexbox are present inside `atoms` folder.
* Combining multiple atoms built molecules like InputWithText, Dropdown etc..,
* Template folder is the total HTML without logic(dump component).
* pages folder decides the behavior of the UI.
* custom-hook: useFormInput is used for input validations.
* `config` folder contains required configuration for sort, search, group options.

Completed Requirements:
Group By, Sorting, Global Search, Add Task, Edit Task, Delete Task, Complete and Re-open Task, Input Validation during Adding Or Editing Task, Tabs for Pending and Completed Task, Completed Tasks are Highlighted.

Technologies used:
Reactjs, useReducer, useContext, useRef, useCallback, useState, useEffect hooks. Lazy and Suspense loader for code-splitting.
Styled-Components(CSS-in-JS Framework) to build css styles.
Styled-system - For responsiveness and modularity of CSS styles using themes/default file.



Link to live app [here](https://system-test.now.sh/) 