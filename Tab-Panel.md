The Material Tabpanel is implemented on top of the [md-tabs](https://material.angularjs.org/1.1.0/demo/tabs) directive; it can be used as a Servoy Tabpanel components.

## Tab Height

The height of the tabpanel has a different behavior depending on the type of its form and of the contained form of the active tab.

When used in a non responsive form the tabpanel size will ALWAYS take it's design dimensions and the height property of the tab will be ignored.

When used in a responsive form the height is determined by the **height** property of the active tab. 
Each tab of the tabpanel can be provided with an **height** value to control its behavior; by default the height property of a tab is undefined.

If the height is undefined (Default) the tabpanel will be as high as the containef form, in case the latter is a responsive form; this behavior is equivalent to the _md-dynamic-height_ behavior of the [md-tabs](https://material.angularjs.org/1.1.0/api/directive/mdTabs) directive. If the contained form instead is an anchored form, the height is flattered to 0 and the contained form won't be visible on the screen.