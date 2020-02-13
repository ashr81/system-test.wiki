* Design Type: Atomic design.   
* Static Type Checker: Typescript.  
* CSS Framework: styled-components.  
* Every component is built ourselves. 

* Bare minimum components like input, text, image, flexbox are present inside `atoms` folder.
* Combining multiple atoms built molecules like InputWithText, Dropdown etc..,
* Template folder is the total HTML without logic(dump component).
* pages folder decides the behavior of the UI.
* custom-hook: useFormInput is used for input validations.
* `config` folder contains required configuration for sort, search, group options.

Link to live app [here](https://system-test.now.sh/) 