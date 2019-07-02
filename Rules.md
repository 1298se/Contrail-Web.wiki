## GITHUB
### Pull Request Reviews (PR)
If you are doing a PR, check out the other person's branch and then do the PR
Basic PR:
1. Check functionality
2. Check folder structure and file naming (whether files are named and placed in correct folders)
3. Check unused imports, extra line spacing, missing EOF newline, etc.
## API

## UI
### Components
If you are developing a new component  
1. Create the folder "component-name" in the "components" folder (lower case with hyphens)
2. If your component includes more than one component, create "component-sub" folder under "component-name"
3. Create the file ComponentName.tsx (PascalCase)
4. Create the componentName.test.tsx  **Note**: this is for testing (camelCase)  
5. Create the componentName.types.ts  **Note**: this is where you define the state types for Typescript (camelCase)
**REFER TO auth AS AN EXAMPLE!**
```
import React, { Component } from "react";

class Example extends Component<any, any> {
  class methods
  public render() {
  }
}

**export default Example**
```
## File name
All **Component Files should be named with PascalCase**  
All **Non-Component Files should be named with camelCase**  
## Folder name
All folders **should be named with all lower case letters and hyphens to split words up**
## Redux
Put all reducers in the src/store/reducers folder with name being {functionality}Reducer.tsx, then import it into rootReducer.tsx.
ex. authReducer. When you access state, you call state.authState.{property}
```

const rootReducer = combineReducers({
  authState: authReducer,
});
```
Put all actions in the src/store/actions folder with name being {functionality}Actions.tsx. Action types are detailed string literals that are meant to map to the reducer. Add this action type string literal to src/store/constants/index.ts file.
To dispatch the actions from the component or get the state, import the following items.
```
import { connect } from "react-redux";
import { Dispatch } from "redux";
import * as actions from "../../../store/actions/{actionsFile}";
```
Then at the end outside you class. 
```
const mapStateToProps = (state: any): any => {
    return {
        authToken: state.authState.authToken,
    };
};

const mapDispatchToProps = (dispatch: Dispatch<actions.AuthTypes>): any => {
    return {
        authUserLogin: (user: firebase.User, authToken: string) => dispatch(actions.authUserLogin(user, authToken)),
        authUserLogout: () => dispatch(actions.authUserLogout()),
    };
};

export default connect(mapStateToProps, mapDispatchToProps)(withStyles(styles)(LoginForm));
```