Components are reusable bits of code that often have html and css tied to it. 

Refer to the [Component class](https://github.com/CassandraSpruit/Vivi/blob/master/src/models/component.class.ts) for more of what goes on in a component. 

For more description on the life cycle of a component read the wiki page on [Component Lifecycle](https://github.com/CassandraSpruit/Vivi/wiki/Component-Lifecycle-(v3)). Note this is for the future v3 version, but is more or less still relevant to v2.

Boilerplate example: [src/app/hi-vivi/hi-vivi.component.ts](https://github.com/CassandraSpruit/Vivi-Boilerplate/blob/master/src/app/hi-vivi/hi-vivi.component.ts)

# Requirements
## File Structure
In order for Vivi to load in the template and style, they **must** be placed in the same folder as the component with the same file name. Additionally, the file names **must** be component-name.component.(ts|html|css|scss).

An example folder would look like this
- app
    - my-cool-component
        - my-cool-component.component.ts
        - my-cool-component.component.html
        - my-cool-component.component.scss

## Class
In order for Vivi to recognize the component, it must have Component at the end of the class name and extends the Component class.

Example:
```javascript
export class HiViviComponent extends Component {
    //
}
```

# Component Properties
* id: string - a unique hash string for that instance of that component
* template: string - a string containing the template. If this is changed in the constructor, it will override the automatic xyz.component.html file. This is useful for testing.
* style: string - a string containing the css or compiled scss. Behaves similar to the template where if this is changed in the constructor, it will override the automatic file.
* element: HTMLElement - contains the HTML element for this component. Use this to query child elements. **Populated right before the load() hook**
* node: Node - contains the HTML node for this component. This is populated on creation of the component.
* parent: Node - contains the HTML node of the parent of this component. **Populated right before the load() hook**
* isLoaded: boolean - defaults to false until the load() hook is run (Deprecated in v3)
* isVisible: boolean - defaults to false until the load() hook is run (Deprecated in v3)
* recipe: Array<ComponentIngredient> - contains a list of child components referenced in the template
* listeners: Array<Listener | ApplicationListener> - contains a list of events that are removed in the destroy() hook
* data: Object - contains any properties provided from any parent components or declared on creation that will be used in the template. It's not required to define this, but it's good practice to keep properties straight.

# Hooks
To read more on hooks, check out the [component lifecycle page](https://github.com/CassandraSpruit/Vivi/wiki/Component-Lifecycle-(v3)).

## load()
The load hook runs immediately after the component is loaded into the DOM. Use this hook to make any queries of the component's HTML element.

## destroy()
Destroy is run just before the component is removed from the DOM. Listeners are unsubscribed during this step. Use this step to clean up anything that needs to be before the component is destroyed.
