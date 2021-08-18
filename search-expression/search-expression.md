# Search Expression

## What is a Search Expression
SearchExpression is an addon to the Search Query Language to express complex queries that might cross-reference multiple providers. Example: give me all objects in my scene using  shader that doesn’t compile.

SearchExpression are a way of specifying a computation that will yield SearchItems. SearchExpression can be chained together to transform or perform set manipulation on SearchItems. This is gives a [LINQ](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) or [SQL](https://en.wikipedia.org/wiki/SQL) like functionnalities to the Search Language.


## How to use Search Expression

Writing any SearchExpression in the Search Window will evaluate it and display is result in the *Expression Tab* of the Search Window:

![](search-expression/img/search_expression_in_window.png)

Alternatively you can force the Expression SearchProvider to yield result by using the `expression:` filter token.

![](search-expression/img/search_expression_provider.png)

## Anatomy of a Search Expression

A SearchExpression always start with a Root expression that can contain inner expressions.

We support many type of SearchExpression:
- query: `t:shader`
- query with nested expression: `t:prefab ref={t:texture}`
- function: `count{t:shader}`
- literal: `3` or `"this is a string literal"`
- property selector: `@path or $mesh` (any identifier beginning with `@` or `$` is assumed to be a property of a SearchItem)

All Expressions yield set of SearchItems (i.e `IEnumerable<SearchItem>`). As a general guideline, the SearchExpression language uses curly braces `{}` to denote set of items. This is a notation similar to the [MAPLE](https://en.wikipedia.org/wiki/Maple_(software)) programming language . It is to be noted that even literal expression like `3` are evaluated internally to a set : `{3}`.

SearchExpression can be chained together:

- `t:prefab ref={t:texture}`
- `count{t={distinct{select{a:assets, @type}}}}`

SearchExpression can contain selectors which will access specific properties of a SearchItem in order to perform an operation:

- `avg{t:shader, @size}` : compute the average of the property size of all shaders in a project.

## Expression Evaluation

SeachExpression evaluation is based on the C# [iterator](https://docs.microsoft.com/en-us/dotnet/csharp/iterators) pattern and make heavy usage of the [yield](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/yield) keyword. This make sure the evaluation is exposed as a fully asynchornous operation and is as non-blocking as possible. It allows each SearchExpression to start its computation before the initial sets of SearchItems are fully computed.

By default all SearchExpression evaluation is done in a worker thread in order to not block the editor. For operations that need to rely on non-thread safe Unity API (like some selector accessor) we have utility api to queue those operations on the main thread and maintain the pattern of *yielding* SearchItems.

## Query Expression

A simple query like `t:shader` is an expression. It yields all the SearchItems corresponding to shaders in your project.

Whats is more interesting is to use the SearchExpression language to specify *multiple queries* in a single expression:

`t:prefab ref={t:texture size>4000}`

This would reads as: Find all prefabs in my project that are referring any texture with a size bigger than 4000 bytes. It would be equivalent to running this:

1) `t:texture size>4000` : this is the list of all 4K textures in my projects.
    - Example for a small project with 3 4K texture it could be `{weapon.png, armor.png, treasure.png}`
2) Then running for each texture found in 1) the following query: `t:prefab ref=<any 4K texture path>
    - For my above example it would run:
    - `t:prefab ref=weapon.png`
    - `t:prefab ref=armor.png`
    - `t:prefab ref=treasure.png`
3) Aggregate all results and return this as a single list of SearchItems. 

As you see SearchExpression Query can be really *compact* and expressive.

Another such example could be:

`t:[shader, material, texture]`

This would read as: find all objects whose types is `shader`, `material` or `texture`. Using a normal query it could be expressed as:

`t:shader or t:material or t:texture`

## Functions

We have created a library of SearchExpression functions that allows to manipulate and transform set of SearchItems. Each of these functions can take multiple arguments and always returns a set of items. Instead of using parenthesis `()` to denote function calls, we have chosen to use curly braces to indicate that these functions mostly takes set of items in parameters and returns set if items as well.

An example of such a function is `count` which count the items of sets passed as parameters and returns a set of count. 

- `count{t:shader}` : this returns a set containing the number of shaders in my project. Ex: `{34}`.
- `count{t:shader, t:texture}` : this returns a set containing the number of shaders and textures in my project. Ex: `{34, 2048}`.

Functions can be chained together. Note that there can only be a single root expression. This pattern is similar to [s-expression](https://en.wikipedia.org/wiki/S-expression) used in the [LISP](https://en.wikipedia.org/wiki/Lisp_(programming_language)) programming language. Here is an example of such a chain of functions being evaluated:

`print{first{10, sort{t:texture, @size}}, "path=@path"}`

This would read as:

1) Find all texture in my project (`t:texture`)
2) Sort all these textures according to their size property (`sort{ #1, @size}`)
3) Take the 10 first textures of this list `first{10, #2}`
4) Print this list on in the console according to a format string where we extract the path property of each resulting items `path=@path`. (`print{#3, "path=@path"`).
5) In recap: this would print the path of the 10 biggest textures in my project.

Functions can have multiple signatures (similar to C#). And they support **optional** and **variadic** parameters.

The most common functions are explained [here](#common-evaluators.html).

The complete list of all functions is [here](#all-evaluators.html)

## Selectors and SearchItems Values
A selector is an identifier denoted using the `@` or `#` prefix. Selectors are a way to access the property of an item in order to do computation, filtering or formatting.

The base selector that any SearchItems supports are:

- `id`: Unique id of this item according to its SearchProvider.
- `value`: Internal value of an item. By default it is its id. But functions can override the value of an item.
- `label`: item label as shown in the Search Window
- `desc` or `description` : item description (second line of the SearchWindow)

![](search-expression/img/item_values.png)

We have also defined a generic selectors that can map to any SerializedProperty of an SearchItem. Example: `$size`, `$path`, etc.

## Naming Expression AKA Alias

You can name SearchExpression to make them easier to display in the Search Window. As an example typing the expression:

`sort{count{t:audio, t:texture}, desc}` 

And looking at the search window:

![](search-expression/img/count_no_alias.png)

It is difficult to know which count corresponds to which type.

Using alias

`sort{count{t:audio as Audio, t:texture as Texture}, desc}` yield a more readable result:

![](search-expression/img/count_with_alias.png)

For dynamic generation of aliases name you could use the `alias` function. As an example the following:

`alias{[1, 2, 3], 'Title $value'}`

would yield items with these labels:

`{Title 1, Title 2, Title 3}`

![](search-expression/img/dynamic_alias.png)

## Expand Operator

The expand operator `...` can be used to expand a SearchExpression in multiple sub expressions. 

`...{expandable expression}` -> `{sub expr 1} {sub expr 2} {sub expr N}`

There are currently 2 expandable SearchExpressions: search query and the `groupBy` function.

### Query expansion

Here is how expression expansion works for a Query. In a small project where we have *3 prefabs, 4 textures and 5 shaders*, if we evaluate the following expression:

`count{t:[prefab, texture, shader]}` -> `{12}`

This is because the result of the query expression `t:[prefab, texture, shader]` is basically the unified list of 12 items of type prefabs, textures and shaders. This could be expressed using a pure search query as: `t:shader or t:texture or t:texture`.

If we want to count the number of each prefabs, textures and shaders we can use the expand operator on a Search Query:

`count{...t:[prefab, texture, shader]}` -> `count{t:prefab, t:texture, t:shader}` -> `{3, 4, 5}`

### groupBy expansion

The `groupBy` function can be used with the expand operator to *return sets of items with grouped by a common key*.

Assuming I have a project with 3 types of asset (prefab, texture and material). Assuming we have a selector @type that returns the type of a SearchItem. The following expression would expand to:

`count{...groupBy{a:assets, @type}}` -> `count{{set of all prefabs}, {set of all textures}, {set of all materials}}`

Generally all SearchExpressions return a *flat list* of items. But coupled with the expand operator the `groupBy` function can be used like the [LINQ GroupBy method](https://docs.microsoft.com/en-us/dotnet/api/system.linq.enumerable.groupby).

## Simple Expression Type

There are other simpler type of SearchExpression that are supported by the evaluation engine. Most of those uses various tokens to disambiguate themselves from Search Query.

### Set

You can express a set of value using the brackets `[]`. A set can contain any type of expression but the SearchExpression parser will assume the elements of a set are literals before assuming they are a SearchQuery.

In the example above the following set would expand to:

`[t:shader, hello, 3]` -> `["t:shader", "hello", 3]` (a set of 2 strings and a number)

By opposition using the `{}` to specify the set would yield a set of 3 queries:

`{t:shader, hello, 3}` -> {<running a query for t:shader>, <running a query for hello>, <running a query for 3>}

### String

String literal can be used as parameters for some functions (such as `format`). You can specify a string literal using single or double quote:

"hello" or 'hello'

Here is the format function taking a format string as parameter:

`format{t:texture, '@path (@size)'}`

### Number

Number literals can used as parameters to functions (such as `first`).

`first{10, t:shader}` -> `{the first 10 shaders return by the 't:shader' query}`

## Complex SearchExpression Functions

These functions are super powerful but more complex to use and understand. So they deserve their own section.

### Print

`print(FormatString | selector, set)`

This function takes a set and a format string that might contains selector and prints the results of each item in the console. This can be useful to debug the values of an item.

In my test project the expression:

`print{'path=@path', t:texture}`

would print the following in the console window:

`[path=Assets/Editor/Content/CustomObjectIndexersTests/mobile_friendly.png,path=Assets/Editor/Content/CustomObjectIndexersTests/non_mobile_friendly.png]`


### Select

Select is a function that performs similarly to SQL Select or LINQ Select: from a given set of SearchItems it creates **a new set of SearchItems** and extracts or transform properties of the original set.

`select(<set>, selectorForLabel, selectorForDesc, otherSelectors...)`

If I run the query `t:texture` in my project I get this:

![](search-expression/img/textures.png)

If I use `select`, I can generate a new set of items where the label is the path and where the description becomes the label:

`select{t:texture, @path, @label}`

![](search-expression/img/select_label_desc.png)

The last selector will also specify the `value` of the item. For the example `select{t:texture, @path, @label}` this means `@label` will also become the `@value` of the SearchItem. So evaluating:

`print{@value, select{t:texture, @path, @label}}` would print

`[mobile_friendly.png,non_mobile_friendly.png]` in the console.

Selectors of a `select` function can also be function themselves. Selectors in those functions will be evaluated according to the SearchItem being processed. The following example reads as follow

`select{t:texture, @path, count{t:prefab ref=@id}}` 

1) For each texture in myproject create a new SearchItem (`t:texture`)
2) whose label is equal to the @path of the texture (`@path`)
3) and whose description is equal to how manu prefab are referring to that texture (`count{t:prefab ref=@id}`). In that example `@id` refers to the `SearchItem.id` of each texture item.

![](search-expression/img/select_texture_with_dynamic_selector.png)

You can assign property value to SearchItem field if you use the alias operator. In the example below:

`print{"@pow", select{t:script, @path as pow}}` -> {'NewBehavior.cs', `PlayerInput.cs`}

This will extract the `@path` property from a SearchItem and assign it to the SearchItem field named `pow` in the new SearchItem created by the `select` function.

### Append

Append works like `select` but instead of returning new items, it adds new properties through selector usage to the existing items.

`append(<set>, selectorForLabel, selectorForDesc, otherSelectors...)`

### GroupBy

`groupBy{set, selector}` -> `{multiple sets of items grouped by their selector}`

Let's say I would like to count the number of assets for each types in my project. How can I do this?

`select{a:assets, @type}` -> `{new set of items with only a @type field}`

`distinct{select{a:assets, @type}}` -> `{sets of items with one of each type}`

The following [Query Expression](#query-expression.html)

`t=distinct{select{a:assets, @type}}` would expand to `t=<assetType1> t=<assetType2> ... t=<assetTypeN>`

By using the Expand Operator](#expand-operator.html) counting the number of each type will be :

`count{...t=distinct{select{a:assets, @type}}}` -> `{numberOfAssetType1, numberOfAssetType2, .. numberOfAssetTypeN}`

`GroupBy` function coupled with  allows you an easier way of doing the above by grouping automatically items according to a Selector. In the example below it creates set of items of the same types. And the [Expand Operator](#expand-operator.html) allows you to expand this flat set of items into multiple sets of the same type.

`count{...groupBy{a:assets, @type}}` -> `{numberOfAssetType1, numberOfAssetType2, .. numberOfAssetTypeN}`

### Where

`where{set, filterString | selector}` 

Where is a general filtering function that accepts a selector or a string containing selector usage and operators (>, ==, ...) to filter elements of a set and returns the new filtered set.

This example filter out numbers according to their value:
`where{[1,2,3,4,5,6,7,8,9,10], '@value>4 and @value<9'}` -> `{5,6,7,8}`

This example find all audio clip containing the word `effect`:
`where{t:AudioClip, @path:effect}`

### Map

`map{set, <string containing selectors to replace>}`

The map operator is a functional way of expressing [Query Expression](#query-expression.html).

The following example:

`map{t:texture, t:prefab ref=$id}` -> `{t:prefab ref=<textureId1>} {t:prefab ref=<textureId2>} ... {t:prefab ref=<textureIdN>}`

will run the query `t:prefab ref=$id` for each of the texture returned by `t:texture`.

This is equivalent to running:

`{t:prefab ref={t:texture}}`


## Query Examples

These are some examples to show how SearchExpression can be used to solve complex request in a project.

- Count prefab usage in scenes and sort by highest usage: 

    `sort{select{p: t:prefab *.prefab, @path, count{a:sceneIndex ref:@path} as count}, @count, "desc"}`

- Sort and count all asset types

    `sort{count{...groupby{a:assets, @type}}, @value, desc}`

- Find the mesh with the most vertices (assuming you have the @vertices Selector available in your project).

    `first{sort{t:mesh, @vertices, desc}}`

- Sort all mesh by their vertex count

    `sort{select{h: t:mesh, @path, @vertices}, @vertices, desc}`

- Count the number of vertices for all meshes

    `sum{select{h:t:mesh, @vertices}}`

- Find all assets referencing a mesh

    `ref=select{p:t:mesh, @path}`

- List prefab scene references count

    `select{p: *.prefab, @path, count{p: a:sceneIndex ref="@path"} as count}`


## All evaluators 

### Primitives
- Alias{Iterable, Text | Selector | Iterable}: Set expression alias | Hints: AlwaysExpand
- Constant{Literal | Function}: Returns the first result for each expressions.
- Query{No signature}:  | Hints: ExpandSupported
- Selector{Literal | Selector}: 
- Set{Variadic | Iterable}: Returns a set of elements from any expressions
- Text{No signature}: Convert the text of any expression to a literal string.

### Set Manipulation
- Append{No signature}: Add selected values to expression results.
- Distinct{Variadic | AnyExpression}: Produces the unique set union of multiple expressions.
- Except{Iterable, Variadic | Iterable}: Produces the set difference of two sequences.
- First{Number, Variadic | Iterable}: Return the first result for each expressions.
    - {Variadic | Iterable} 
- GroupBy{Iterable, Optional | Selector}: Group search result by a specified @selector | Hints: ExpandSupported
- Intersect{No signature}: Produces the set intersection of two sequences.
- Last{Number, Variadic | Iterable}: Return the last result for each expressions.
    - {Variadic | Iterable} 
- Union{Variadic | AnyExpression}: Produces the unique set union of multiple expressions.

### Transformers
- Apply{Iterable, Variadic | Text | Function}: Create a chain of transformation for search results. | Hints: Default, DoNotValidateArgsSignature, ImplicitArgsLiterals
- Format{Text | Selector, Variadic | AnyValue}: Convert arguments to a string allowing you to format the result.
    - {Variadic | AnyValue} 
- Map{Iterable, AnyValue}: Map an expression results to form a new expression using variables.
- Random{Variadic | Iterable}: Randomly pick a result for each expressions.
- Select{No signature}: Create new results by selecting which value and property to take.
- Sort{No signature}: Sort expression results based on a criteria.

### Predicates
- Empty{Variadic | AnyValue}: Return true for each elements that is not true(ish).
- IsTrue{Variadic | AnyValue}: Return true for each elements that is true(ish).

### Set Filtering
- eq{Iterable, Selector, Literal | QueryString}: Keep search results that have an equal value.
    - {Iterable, Literal | QueryString} 
- gt{Iterable, Selector, Literal | QueryString}: Keep search results that have a greater value.
    - {Iterable, Literal | QueryString} 
- gte{Iterable, Selector, Literal | QueryString}: Keep search results that have a greater or equal value.
    - {Iterable, Literal | QueryString} 
- lw{Iterable, Selector, Literal | QueryString}: Keep search results that have a lower value.
    - {Iterable, Literal | QueryString} 
- lwe{Iterable, Selector, Literal | QueryString}: Keep search results that have a lower or equal value.
    - {Iterable, Literal | QueryString} 
- neq{Iterable, Selector, Literal | QueryString}: Keep search results that have a different value.
    - {Iterable, Literal | QueryString} 
- Where{Iterable, Text | Selector | QueryString}: Exclude search results for which the expression is not valid.

### Math
- Avg{Selector, Variadic | Iterable}: Find the average value for each expressions.
    - {Variadic | Iterable} 
- Count{Variadic | Iterable}: Count the number of results in an expression.
- Max{Selector, Variadic | Iterable}: Find the maximum value for each expressions.
    - {Variadic | Iterable} 
- Min{Selector, Variadic | Iterable}: Find the minimal value for each expressions.
    - {Variadic | Iterable} 
- Sum{Selector, Variadic | Iterable}: Compute the sum value for each expressions.
    - {Variadic | Iterable} 

### Control Flow
- If{AnyValue, AnyValue, Optional | AnyValue}: Return a different set of results based on the condition value.

### Utility
- Print{Text | Selector, Variadic | Iterable}: Print expression results in the console.
    - {Variadic | Iterable} 
- ToBoolean{Variadic | AnyValue}: Convert arguments to booleans.
- ToNumber{Variadic | AnyValue}: Convert arguments to a number.

# Customizing the SearchExpression Language

The SearchExpression language has been setup to be heavily customizable. We have API to customize all parts of the framework:

- Parser : you can register new parser to support new expression tokens delimiters.
- Evaluator : you can register new Evaluators and use the EvaluatorUtils library to help you batch process SearchItems.

Currently all these APIs are internal until we finalize the design of the language.