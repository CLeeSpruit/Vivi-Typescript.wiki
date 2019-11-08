# Creation
### Module Factory
- Registers the component and creates a component factory for it
- Loads the first component, by firing the create() fn

### Component Factory
#### Constructor
- Creates a fake instance of component to grab style information
- Appends style to head
- Destroys fake component

#### Create(data: ComponentParams) - Returns a Component of that Factory
- _Preferred method to add components via JS_
- Fires component constructor, adds mapped services
- Assigns data object from ComponentParams
- Fires the Component.create() fn
- Adds the component to factory map

### Component Class
#### Constructor(data: ComponentParams = {}, ...services)
- Assigns an id
- Assigns any default services (like ApplicationEventService)
- Assigns and loads template and style based off of constructor name
- Parses template and assigns ogNode and parsedNode
- Creates any children from the template

#### Append (parent: HTMLElement, doNotLoad: boolean)
- Appends the parsed node to parentEl (document body if none)
- Assigns element and parent
- If doNotLoad is not added, runs the loadAll() hook

#### LoadAll()
- Called by Append if doNotLoad is false
- Also called by ComponentIngredient.load() so children are only loaded when the parent is ready
- Required: Component.append() needs to be called before loading the component. An error will be thrown otherwise
- Loads ViviElements and binds them to any events
- Runs the load hook

#### Load()
- The last step in the component load sequence
- User hook to add in any steps that should be done once the component is loaded

# Destruction
### Component Factory
### Destroy(id: string)
- _Preferred method to remove components via JS_
- Runs Component.Destroy()
- Removes the node from the DOM
- Removes the component from the factory map

### Component Class
#### Destroy()
- Removes any listeners adds to the component
- Runs destroy fn for any child components
- User can hook into this function to clean up anything before the component is removed