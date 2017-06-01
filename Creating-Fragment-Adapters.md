# Basic Tasks of a `FragmentAdapter`

1. Override `onCreateEditorItem`
2. Assigning the value of the `fragment` to the `editorItem`.
3. Assigning the new value of the `fragment` when user changed it.
4. Setting the `unsavedChanges` variable to `true` when content changes.
5. Initialize the `editorItem` property.

You can follow this example:
```typescript
class MyFragmentAdapter{
  /**
   * (1) Override to handle
  */
  onCreateEditorItem(){
    
    let t = new TextboxItem();

    // (2) 
    t.value = this.fragment.value;

    t.valueChanged.add(() => {
      // (3)
      this.fragment.value = t.value;
     
      // (4)
      this.unsavedChanges = true;
    });

    // (5)
    this.editorItem = t;
  }
}
```

# Registering a FragmentAdapter
FragmentAdapters will not be registered unless they are registered previously to showing the PageEditor.

```typescript
// Registers MyFragmentAdapter for html handling, 
//  overriding the current html handler.
FragmentAdapterManager.register('html', 'MyFragmentAdapter');
```

# Providing Items for Ribbon
Ribbon shows tools for the adapter when the adapter's `editorFocus` event is triggered. In order to provide items for the ribbon, the adapter must inform when the focus is received, because is not automatically handled by the `FragmentAdapter` base class.

```typescript
class MyFragmentAdapter{

  tabEdit: TabItem
  txt: TextboxItem

  constructor(){
    this.tabEdit = new Tab("Edit");

    // Send focus to editor when focus on textbox
    this.focus.add(() => this.onEditorFocus());
    this.blur.add(() => this.onEditorBlur());
  }

  getEditorTabs(): TabItem[]{
    return [this.tabEdit]
  }

  getEditorTabItems(): Item[]{
    let btn = new ButtonItem("Undo", null, () => this.undo());
    btn.tab = this.tabEdit;
    return [btn];
  }
}
```


