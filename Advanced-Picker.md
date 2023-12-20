The [Search Window](https://docs.unity3d.com/Manual/search-overview.html) is great at presenting various items especially assets and GameObjects. It allows to select items and act on them. It is a short step to assume that it could replace the Classic Object Picker.

![classic](SearchPicker/classic_object_picker.png)

Good news: Unity already supports this workflow through the Advanced Object Picker (powered by the Search Window framework). Using this Advanced Object Picker has the following advantages over the Classic one:

- The Advanced Picker has way more filtering capabilities (both for assets and GameObjects).
- All the filters can be easily found using the Visual Query Builder:
![filters](SearchPicker/SearchPicker_filters.png)

 We will explore how you can customize Unity to use this Advanced Picker both trough Editor Preferences and APIs. All of the code presented in this article comes from the [Samples](https://github.com/Unity-Technologies/com.unity.search.extensions/tree/main/projects/Samples) project of the [SearchExtension](https://github.com/Unity-Technologies/com.unity.search.extensions) package.

## SearchContextAttribute
When creating a new component referencing UnityEngine.Object you can use the [SearchContextAttribute](https://docs.unity3d.com/ScriptReference/Search.SearchContextAttribute.html) to specify that you want to use the Advanced Picker.

```cs
// You can specify an initial query, a search provider and some SearchViewFlags
[SearchContext("t:texture filtermode=0", "asset", SearchViewFlags.OpenInBuilderMode | SearchViewFlags.GridView)]
public Texture pixelArtTexture;
```

This example can be seen in [Picker_SearchContext.cs](https://github.com/Unity-Technologies/com.unity.search.extensions/blob/main/projects/Samples/Assets/Scripts/Picker_SearchContext.cs):

![exa](SearchPicker/SearchContext_Examples.png)

Pressing the object field next to the `Pixel Art` property will pop this picker:

![exa](SearchPicker/SearchContext_pixel_art.png)

The biggest advantage of using a [SearchContextAttribute](https://docs.unity3d.com/ScriptReference/Search.SearchContextAttribute.html) is to allow you to specify an initial query that can further discriminate which assets to present to the user.

The [Picker_SearchContext.cs](https://github.com/Unity-Technologies/com.unity.search.extensions/blob/main/projects/Samples/Assets/Scripts/Picker_SearchContext.cs) file contains multiple usages of SearchContextAttribute:

### Find all scripts where the Picker is in ListView.
```cs
[SearchContext("p:t:script", "asset", SearchViewFlags.ListView)]
public MonoScript myProjectScript;
```
![exa](SearchPicker/SearchContext_script_listview.png)


### Find all scripts in Assets or in Packages with the word "overlay" in their name
```cs
[SearchContext("p:t:script overlay", "adb", SearchViewFlags.Packages | SearchViewFlags.CompactView)]
public MonoScript myPackageScript;
```
![exa](SearchPicker/SearchContext_script_package_compact.png)


### Find all materials with a shader that contains the word `New`
```cs
[SearchContext("p:shader:New", assetProviders, SearchViewFlags.HideSearchBar)]
public Material materialNoSearchBar;
```
![exa](SearchPicker/SearchContext_material_no_searchbar.png)

### Find all shaders with the word `unlit` in their name
```cs
[SearchContext("p:t:shader unlit", "asset", SearchViewFlags.OpenInBuilderMode | SearchViewFlags.ListView)]
public Shader unlitShader;
```
![exa](SearchPicker/SearchContext_unlit_shader.png)


### SearchContext and SearchExpression
This one example is a bit more complex and powerful. It uses the `ref:` filter and the [SearchExpression](https://docs.unity3d.com/Manual/search-expressions.html) language to find *all materials* referencing *any shaders* with unlit in their name.

```cs
// Find all material referencing any shader with unlit in its name
[SearchContext("p:t:material ref:{t:shader unlit}", "asset")]
public Material materialWithUnlitShader;
```
![exa](SearchPicker/SearchQuery_material_ref_unlit_shaders.png)

If you want to dig deeper in SearchExpression and what this powerful query language allows feel free to read this [primer](https://github.com/Unity-Technologies/com.unity.search.extensions/wiki/Search-Expressions).

### SearchContext and SearchQueryAsset
If you have read my previous article about [SearchQueryAsset](https://github.com/Unity-Technologies/com.unity.search.extensions/wiki/Collection-Tool), you know these assets can encapsulate a query and its view state. You can use the path or guid of a SearchQuery to setup an Advanced Picker:

```cs
// Open Picker with a preloaded SearchQueryAsset specified by its path
[SearchContext("Assets/Queries/t_sprite.asset", assetProviders)]
public Sprite searchQueryPathSprite;

// Open Picker with a preloaded SearchQueryAsset specified by its guid
[SearchContext("40060e4225366c64a9e24cd17cc9fdc1", assetProviders)]
public Sprite searchQueryGuidSprite;
```
![exa](SearchPicker/SearchContext_searchquery.png)

### Custom Query Builder Types Selector
This example is even more crazy: it uses the VisualQueryBuilder marker language to specify a constrained list of 3 types to show in the Type DropDown.
```cs
[SearchContext("p: t:<$list:Texture2D, [Texture2D, Material, Shader]$>", "asset", SearchViewFlags.OpenInBuilderMode | SearchViewFlags.DisableBuilderModeToggle)]
public UnityEngine.Object myObjectOfConstrainedTypes;
```
![exa](SearchPicker/SearchContext_constrained_types.png)

## Advanced Object Selector
If you want to cast a wider net and use the Advanced Picker for ALL workflows and not just for some specific properties take a look at the Search Preferences page:

![exa](SearchPicker/Search_preferences.png)

If the `Advanced` Object Selector is chosen AND if the `Default Advanced Selector` option is toggled, it means ALL `ObjectFields` in the editor will use an Advanced Picker:

![exa](SearchPicker/general_advanced_picker.gif)

If you either do not want the Advanced Picker for all workflows or you would like a custom Advanced Picker for a specific Unity Types: the [AdvancedObjectSelectorAttribute](https://docs.unity3d.com/ScriptReference/SearchService.AdvancedObjectSelectorAttribute.html) has got you covered. This attribute allows you to define a function that will let you customize an AdvancedPicker for *all usages* of a specific type.

The [Picker_AdvancedMaterialSelector.cs](https://github.com/Unity-Technologies/com.unity.search.extensions/blob/main/projects/Samples/Assets/Editor/PickerExamples/Picker_AdvancedMaterialSelector.cs) in the SearchExtensions package has a nice example of such usage:

```cs
const string MaterialSelectorId = "material_selector";

// Callback that decide if the current ObjectSelector context can be applied to this special Picker
[AdvancedObjectSelectorValidator(MaterialSelectorId)]
static bool CanOpenSelector(ObjectSelectorSearchContext context)
{
    // This selector only works for assets.
    if ((context.visibleObjects & VisibleObjects.Assets) == 0)
        return false;

    // This selector only supports materials and their derived types.
    if (!OnlyMaterialTypes(context))
        return false;

    return true;
}

static bool OnlyMaterialTypes(ObjectSelectorSearchContext context)
{
    var requiredTypes = context.requiredTypes.Zip(context.requiredTypeNames, (type, name) => new Tuple<Type, string>(type, name));
    return requiredTypes.All(typeAndName =>
    {
        return typeAndName.Item1 != null && typeof(Material).IsAssignableFrom(typeAndName.Item1) ||
            typeAndName.Item2.Contains("material", StringComparison.OrdinalIgnoreCase);
    });
}

[AdvancedObjectSelector(MaterialSelectorId, "Unlit Material", 1)]
static void SelectObject(AdvancedObjectSelectorEventType evt, in AdvancedObjectSelectorParameters args)
{
    // evt will allow you to do stuff when starting/ending a search session.
    // In our case we only want to decide how to open our picker:
    if (evt != AdvancedObjectSelectorEventType.OpenAndSearch)
        return;

    var selectContext = args.context;
    var selectHandler = args.selectorClosedHandler;
    var trackingHandler = args.trackingHandler;

    // This selector handles any kind of materials, but if a specific material type is passed
    // in the context, then only this type of material will be shown.
    var searchText = "t:material ref:{t:shader unlit}";
    var searchContext = SearchService.CreateContext("asset", searchText);
    var viewState = new SearchViewState(searchContext,
        SearchViewFlags.GridView |
        SearchViewFlags.OpenInBuilderMode |
        SearchViewFlags.DisableSavedSearchQuery)
    {
        windowTitle = new GUIContent("Material Selector with unlit shader"),
        title = "Material with unlit shader",
        selectHandler = (item, canceled) => selectHandler(item?.ToObject(), canceled),
        trackingHandler = (item) => trackingHandler(item?.ToObject()),
        position = SearchUtils.GetMainWindowCenteredPosition(new Vector2(600, 400))
    };
    SearchService.ShowPicker(viewState);
}
```

Basically you will need to do this:

1) Register an [AdvancedObjectSelectorValidatorAttribute](https://docs.unity3d.com/ScriptReference/SearchService.AdvancedObjectSelectorValidatorAttribute.html) to tell the system that it should use your custom Advanced Picker for a specific type (in the example above: `Material`).

2) Then register an [AdvancedObjectSelectorAttribute](https://docs.unity3d.com/ScriptReference/SearchService.AdvancedObjectSelectorAttribute.html) to create a [SearchContext](https://docs.unity3d.com/ScriptReference/Search.SearchContext.html) who handles the initial query customization.

3) After that, create a [SearchViewState](https://docs.unity3d.com/ScriptReference/Search.SearchViewState.html) to further customize the appearance of the Picker View. 

4) Finally use the [SearchService](https://docs.unity3d.com/ScriptReference/Search.SearchService.html) to [show the picker](https://docs.unity3d.com/ScriptReference/Search.SearchService.ShowPicker.html)!

This Advanced Picker Selector will be visible in the Search Preference page where you can enable or disable it:

![exa](SearchPicker/AdvancedPicker_selector.png)

Now when clicking on *any* Material `ObjectField` you will get this: 

![exa](SearchPicker/AdvancedPicker_material_unlit.png)

## Advanced Picker from an EditorWindow

If you have a custom [EditorWindow](https://docs.unity3d.com/ScriptReference/EditorWindow.html) or a custom [Inspector](https://docs.unity3d.com/ScriptReference/Editor.html) you can embed an Advanced Picker in it. We have seen above that you can invoke the Advanced Picker with the [SearchService](https://docs.unity3d.com/ScriptReference/Search.SearchService.html). But did you know that the [ObjectField](https://docs.unity3d.com/ScriptReference/Search.ObjectField.html) supports being initialized with a [SearchContext](https://docs.unity3d.com/ScriptReference/Search.SearchContext.html)?

The file [Picker_SearchServiceShowPicker.cs](https://github.com/Unity-Technologies/com.unity.search.extensions/blob/main/projects/Samples/Assets/Editor/PickerExamples/Picker_SearchServiceShowPicker.cs) has a great example of both of these usages:

```cs
public class Picker_SearchServiceShowPicker : EditorWindow
{
    private void OnEnable()
    {
        var flags = SearchViewFlags.OpenInBuilderMode | SearchViewFlags.ListView | SearchViewFlags.DisableBuilderModeToggle;

        var searchContext = SearchService.CreateContext("asset", "t:material ref:{t:shader unlit}");
        var objecField = new ObjectField("Material");
        objecField.searchContext = searchContext;
        objecField.searchViewFlags = flags;
        rootVisualElement.Add(objecField);

        var nothingSelected = "No Material Selected";
        var label = new Label(nothingSelected);
        var button = new Button(() =>
        {
            var searchViewState = new SearchViewState(searchContext)
            {
                ignoreSaveSearches = true
            };
            SearchService.ShowPicker(searchContext, (item, canceled) =>
            {
                if (canceled)
                    label.text = nothingSelected;
                else
                    label.text = item.label;
            });
        });
        button.text = "Show Picker and select material";
        rootVisualElement.Add(button);
        rootVisualElement.Add(label);
    }

    [MenuItem("Window/Search/Select Some Material")]
    static private void OpenMyMaterialPicker()
    {
        GetWindow<Picker_SearchServiceShowPicker>();
    }
}
```

Activating the menu item: `Window/Search/Select Some Material` will pop this *ugly* Window with 2 different Picker workflows:

![exa](SearchPicker/AdvancedPicker_EditorWindow.gif)

## Bonus
One last example for the road: did you know that you could open a new scene in Unity using the Advanced Picker? We tought it could replace the `Ctrl+O` workflow which pops an awful File Dialog (that let you navigate anywhere on disk) but life and its mysteries prevented us to do so. Instead we added this option in the `Window/Search` main menu:

![exa](SearchPicker/AdvancedPicker_scene_menu.png)

![exa](SearchPicker/AdvancedPicker_scene.png)

Bonus points if you noticed you can even access the [Scene Templates](https://docs.unity3d.com/Manual/scene-templates.html) of your project through the same Picker! Feel free to rebind `Ctrl + O` to this Menu Item:

![exa](SearchPicker/AdvancedPicker_scene_shortcut.png)


## Conclusion

I hope this gave a good overview of the benefits of using an Advanced Picker to create more precise query allowing you to pick object more rapidly. There are various APIs available to tailor the Advanced Picker to your needs and many internal teams within Unity are converting their Object Selection workflows to use the Advanced Picker.