Fragment plugins allows you to hook to system events, both on Client and Server.

- [Server Events](#server-events)
- [Client Events](#client-events)

# Server Events

Event Name                   | Cancellable | Occurs
-----------------------------|-------------|------------------------------------
after_head_include           | Yes         |
after_page_load              | No          | After `$page` object has loaded
after_render_head            | No          | After `head()` ends printing
after_scripts_print          | No          | 
after_settings_print         | No          |
after_styles_print           | No          | After the styles have been printed
after_template_include       | No          | After the template is included
after_theme_choose           | No          | After the theme is selected
backend_render               | No          | Called when rendering the backend Document
before_head_include          | Yes         |
before_page_load             | No          | Before `$page` object is loaded
before_render_head           | No          | Before `head()` starts printing
before_scripts_print         | No          | 
before_styles_print          | No          | Before styles will be printed
before_settings_print        | No          |
before_template_include      | Yes         | Before the template is included
before_theme_choose          | No          | Before the theme is selected
dispatch_initialized         | No          | Dispatcher has been initialized
dispatch_finalized           | No          | Dispatcher has been finalized
get_global_configuration_settings|No       | Gets additional global configuration settings


# Cancellable Events
This means that the event may cancel the action it represents. To cancel the event, the result of the event must be **`false`**.

For example, the `before_template_include` cancels the including of the template.
```php
   event_register('before_template_include', function(){
     // Cancel template including
     return false;
   });
```

## before_template_include
You can alter the name of the template being used, by changing the value of the `$GLOBALS['template']` variable.

**Cancel behavior:** Cancels the include of the template. [Dispatch](https://github.com/menendezpoo/Fragment/wiki/Templates-Available-API#the-dispatch) will print no output by itself.

## before_theme_choose
You can use this event to alter the way Fragment chooses a theme. You just have to alter the `$GLOBALS['fragment-theme']` variable.

## get_global_configuration_settings
Use this method to append additional configuration settings requests globally.

**Return**: `IGlobalConfigurationSettings`

**Note**: The `icon` part of the `IGlobalConfigurationSettings` object must be a static property of `LinearIconItem`

```php
/**
 * Ask for hometown and birthday in Global Settings
 */
register_event('get_global_configuration_settings', function(){
  return array(
    'hometown' => {
      'icon' => 'home'
    },
    'birthday' => {
      'icon' => 'cake'
    }
  );
});
```

# Client Events
Client events are powered by the definition of the following methods:

- `latte.fragment_event_register` Registers an event.
- `latte.fragment_event_raise` Raises an event.

## Backend Explorer Root Nodes
This events occur when populating the backend's explorer. Use this events to add custom nodes to the tree.

Event Name                              | Occurs
----------------------------------------|------------------------------------
backend-explorer-roots-before           | Before roots populate operation
backend-explorer-roots-pages-before     | Before population of "Pages" node
backend-explorer-roots-pages-after      | After population of "Pages" node
backend-explorer-roots-mgmt-before      | Before *management* Nodes
backend-explorer-roots-mgmt-after       | After *management* Nodes
backend-explorer-roots-after            | After population operation

**Event Object**

The event object obeys the following interface:
```typescript
{
  items: ExplorerItem[] = [];
}
```
Use the `items` property to add nodes to the tree.

**Example**. Add a custom node to the explorer after the "Pages" node:
```typescript
fragment_event_register('backend-explorer-roots-pages-before', (e) => {
    // Add custom node
    e.items.push(new MyOwnExplorerItem());
});
```
