The [Search Window](https://docs.unity3d.com/Manual/search-overview.html) is great at presenting various items especially assets and GameObjects. It allows to select items and act on them. It is a short step to assume that it could replace the Classic Object Picker.

![classic](SearchPicker/classic_object_picker.png)

Good news: Unity already supports this workflow through the Advanced Object Picker workflow (powered by the Search Window framework). Using this Advanced Object Picker has the following advantages over the Classic one:

- The Advance filter supports way more filter (both for assets and gameobjects).
- All the filters can be exposed through the Visual QueryBuilder:
![filters](SearchPicker/SearchPicker_filters.png)



All of the code presented in this article comes from the [SearchExtension package](https://github.com/Unity-Technologies/com.unity.search.extensions).

## SearchContextAttribute
When creating a new component referencing UnityEngine.Object you can use the [SearchContextAttribute](https://docs.unity3d.com/ScriptReference/Search.SearchContextAttribute.html) to specify that you want to use the Advanced picker.

```cs
// You can specify an initial query, a search provider and some SearchViewFlags
[SearchContext("t:texture filtermode=0", "asset", SearchViewFlags.OpenInBuilderMode | SearchViewFlags.GridView)]
public Texture pixelArtTexture;
```

This example can be seen in [Picker_SearchContext.cs](https://github.com/Unity-Technologies/com.unity.search.extensions/blob/main/projects/Samples/Assets/Scripts/Picker_SearchContext.cs):

![exa](SearchPicker/SearchContext_Examples.png)

Pressing the object field next to the `Pixel Art` property will pop this picker:

![exa](SearchPicker/SearchContext_pixel_art.png)

The biggest advanatge of using a [SearchContextAttribute](https://docs.unity3d.com/ScriptReference/Search.SearchContextAttribute.html) is to allow you to specify an initial query that can further discriminate which assets to present to the user.

The [Picker_SearchContext.cs](https://github.com/Unity-Technologies/com.unity.search.extensions/blob/main/projects/Samples/Assets/Scripts/Picker_SearchContext.cs) file contains multiples usage of SearchContextAttribute:

```cs
[SearchContext("p:t:script", "asset", SearchViewFlags.ListView)]
    public MonoScript myProjectScript;
```
![exa](SearchPicker/SearchContext_script_listview.png)


```cs
// Find any script in Assets or in Packages with the word "overlay" in its name
    [SearchContext("p:t:script overlay", "adb", SearchViewFlags.Packages | SearchViewFlags.CompactView)]
    public MonoScript myPackageScript;
```
![exa](SearchPicker/SearchContext_script_package_compact.png)


```cs
// Find all material with a shader that contains the word "New"
    [SearchContext("p:shader:New", assetProviders, SearchViewFlags.HideSearchBar)]
    public Material materialNoSearchBar;
```
![exa](SearchPicker/SearchContext_material_no_searchbar.png)

```cs
// Find all shader with unlit in its name
    [SearchContext("p:t:shader unlit", "asset", SearchViewFlags.OpenInBuilderMode | SearchViewFlags.ListView)]
    public Shader unlitShader;
```
![exa](SearchPicker/SearchContext_unlit_shader.png)

This one example is a bit more complex and powerful. It uses the `ref:` filter and the SearchExpression language to find any material referencing any shaders with unlit in its name.

```cs
// Find all material referencing any shader with unlit in its name
    [SearchContext("p:t:material ref:{t:shader unlit}", "asset")]
    public Material materialWithUnlitShader;
```
![exa](SearchPicker/SearchQuery_material_ref_unlit_shaders.png)

If you have read about SearchQueryAsset, you know these assets can encapsulate a query and all its view state. You can use the path or guid of a SearchQuery to setup a picker:

```cs
// Open Picker with a preloaded SearchQueryAsset specified by its path
    [SearchContext("Assets/Queries/t_sprite.asset", assetProviders)]
    public Sprite searchQueryPathSprite;

    // Open Picker with a preloaded SearchQueryAsset specified by its guid
    [SearchContext("40060e4225366c64a9e24cd17cc9fdc1", assetProviders)]
    public Sprite searchQueryGuidSprite;
```
![exa](SearchPicker/SearchContext_searchquery.png)

This example is even more crazy in that it uses QueryBuilder marker language to specify a constrained list of 3 types in the Type DropDown.
```cs
[SearchContext("p: t:<$list:Texture2D, [Texture2D, Material, Shader]$>", "asset", SearchViewFlags.OpenInBuilderMode | SearchViewFlags.DisableBuilderModeToggle)]
    public UnityEngine.Object myObjectOfConstrainedTypes;
```
![exa](SearchPicker/SearchContext_constrained_types.png)

## Advanced Object Selector
If you want to cast a wider net and use the Advanced Picker for ALL workflows and not just for some specific properties take a look at the Search Preferences page:

![exa](SearchPicker/Search_preferences.png)

If the `Default Advanced Selector` option is toggled, it means ALL `ObjectFields` in the editor will use an Advanced Picker.

![exa](SearchPicker/general_advanced_picker.gif)

Now let say, you either do not want the Advanced Picker for all workflows or you would like an Advanced Picker for a specific Unity Type: the [AdvancedObjectSelectorAttribute](https://docs.unity3d.com/ScriptReference/SearchService.AdvancedObjectSelectorAttribute.html) has got you covered. This attribute allows you to define a function that will allow you to customize an AdvancedPicker for all usages of a specific types.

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

Basically you will need to register a [AdvancedObjectSelectorValidatorAttribute](https://docs.unity3d.com/ScriptReference/SearchService.AdvancedObjectSelectorValidatorAttribute.html) to tell the system that you have an overlord for a specific type. Then register a [AdvancedObjectSelectorAttribute](https://docs.unity3d.com/ScriptReference/SearchService.AdvancedObjectSelectorAttribute.html) to handle the customization of the [SearchContext](https://docs.unity3d.com/ScriptReference/Search.SearchContext.html) who handles all the query customization. Then create a [SearchViewState](https://docs.unity3d.com/ScriptReference/Search.SearchViewState.html) to handle all the Advanced Picker view customization. Then use the [SearchService](https://docs.unity3d.com/ScriptReference/Search.SearchService.html) to [show the picker](https://docs.unity3d.com/ScriptReference/Search.SearchService.ShowPicker.html).

This Advanced Picker Selector will be visible in the Search Preference page:

![exa](SearchPicker/AdvancedPicker_selector.png)

When clicking on any Material you will see this picker: 

![exa](SearchPicker/AdvancedPicker_material_unlit.png)

## Advanced Picker from an EditorWindow

If you have a custom [EditorWindow](https://docs.unity3d.com/ScriptReference/EditorWindow.html) or a custom [Inspector](https://docs.unity3d.com/ScriptReference/Editor.html) you can embed an Advanced Picker in your UI.

We have seen above that you can invoke the Advanced Picker with the [SearchService](https://docs.unity3d.com/ScriptReference/Search.SearchService.html). But did you know that the [ObjectField](https://docs.unity3d.com/ScriptReference/Search.ObjectField.html) supports being initialized with a [SearchContext](https://docs.unity3d.com/ScriptReference/Search.SearchContext.html)?

The file [Picker_SearchServiceShowPicker.cs](https://github.com/Unity-Technologies/com.unity.search.extensions/blob/main/projects/Samples/Assets/Editor/PickerExamples/Picker_SearchServiceShowPicker.cs) has both examples:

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

Opening this window will allow this workflow:

![exa](SearchPicker/AdvancedPicker_EditorWindow.gif)

One bonus example: did you know that you could open a new scene in Unity using the Advanced Picker? We tought it could replace the Ctrl+O workflow which pops an awful File Dialog (anywhere on disk) but life works in mysterious ways. So we put this option in the Search menu:

![exa](SearchPicker/AdvancedPicker_scene_menu.png)

![exa](SearchPicker/AdvancedPicker_scene.png)

Bonus point if you noticed you could even access the [Scene Templates](https://docs.unity3d.com/Manual/scene-templates.html) of your project through the same Picker! Feel free to rebind `Ctrl + O` to this Menu Item:

![exa](SearchPicker/AdvancedPicker_scene_shortcut.png)


## Conclusion

I hope this has give you a good overview of the benefits of using an Advanced Picker to create more precise query allowing you to pick objects more rapidly. There are various APIs available to tailor the Advanced Picker to your needs and many internal teams within Unity are converting there Object Selection workflow to use this Picker.