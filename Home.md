Welcome to the angularmaterial wiki!

'angularmaterial' is a Web Components package based on the Angular Material library. The Angular Material project is an implementation of Material Design in Angular.js. This project provides a set of reusable, well-tested, and accessible UI components based on the Material Design system.

# Warning

The performance of Angular Material library and furthermore of the Angular Material Web Components are not optimal on Windows based browsers (IE, Edge). Is strongly reccomanded to use this set of components only if the browser systems your application should support does not include IE and/or Edge. Note that using Angular Material Components has perfomance impact also on the HTML5 Servoy Form Editor itself on Windows based systems.

Also note that Material Components are better suited to be used in responsive forms. [Read here](#material-components-and-form-designer)

# Material Components

* Auto Complete
* Button
* Calendar
* Check
* Input
* Radio
* Select
* Switch
* [Tab panel](https://github.com/Servoy/angularmaterial/wiki/Tab-Panel)
* Text area

# Material Components and Form Designer

Because of their style, the Angular Material components are suited for responsive forms. Usage of material components in non responsive forms is allowed but correct dimensions are not fully enforced in this case. Some of the components, such as Input and Auto Complete, are not enforced to be within the size boundaries (width-height) set in the form designer but may overflow it.