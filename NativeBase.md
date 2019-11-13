# NativeBase

NativeBase is an npm module for React Native that allows for streamlined styling. All styles are centralized in a single folder. In order to use the components you need to import them and then give it the class name that you want the component to use

## Why?

We chose to go with NativeBase for styling our application because it centralizes all styles for a component and minimizes JSX bloat for specifying a style

Other solutions require importing extra components or variables and usually limit your flexibility for a component. With NativeBase we can solve both by predefining component class styles and then just passing a variable name as a prop to apply them. Its pretty elegant and keeps JSX clean but in turn increases the learning curve for the application

## Example

Instead of importing components from React Native like:

```javascript
import { View } from "react-native"
```

1. Do this:

    ```javascript
    import { View } from "native-base"
    ```

2. When you want to use a customized style just simply put the class name as a prop

    ```JSX
    <View class1>
        { content }
    </View>
    ```

3. Now to define the `class1` style:

    Navigate to the `native-base-theme` folder in the repo. Here you will find:

    1. `components` folder
        * This is where all components are defined with their custom style classes
    2. `variables` folder
        * This is where global values (like #`logoColor` or `DEVICE_HEIGHT`) are provided that the components may import

    In `components` you will find a `View.js` file. Opening it will reveal something like: 
    ```JSX
    import variable, { platform, PLATFORM } from './../variables/commonColor'

    export default _ => {

      const { ui, text } = variable.councils

      return {
        '.class1': {
            padding: variable.contentPadding
        },
        '.otherClass': {
            display: 'flex'
        }
      }

    }
    ```

    So we can see that when we add `class1` to a View element it will search in `native-base-theme/components/View.js` for the `.class1` attribute and will apply padding of a variable we defined in the `variables` folder