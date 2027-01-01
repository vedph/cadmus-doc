---
title: "Extending Rendition" 
layout: default
parent: Rendition
nav_order: 4
---

# Extending Rendition

- [Extending Rendition](#extending-rendition)
  - [Running the Process from Code](#running-the-process-from-code)
  - [Adding Assemblies](#adding-assemblies)
  - [Writing Components](#writing-components)
    - [Common Rules](#common-rules)
    - [Context Supplier](#context-supplier)
    - [Text Part Flattener](#text-part-flattener)
    - [Text Tree Filter](#text-tree-filter)
    - [Text Tree Renderer](#text-tree-renderer)
    - [JSON Renderer](#json-renderer)
    - [Text Filter](#text-filter)
    - [Item Composer](#item-composer)

This page is for developers who want to use rendition in their own code, or add new components to it. It assumes that you have read about the [architecture](architecture) and the [configuration](config).

## Running the Process from Code

To run an export you need:

1. a [configuration](config) document.
2. a rendering factory built from it, via a factory provider.
3. a Cadmus repository to load items.

```cs
using Cadmus.Core;
using Cadmus.Core.Storage;
using Cadmus.Export;
using Cadmus.Export.Config;
using Cadmus.Export.ML;

static void Export(string json, string connectionString,
    ICadmusRepository repository)
{
    // build the factory, adding the assembly with TEI components
    StandardRenderingFactoryProvider provider = new();
    CadmusRenderingFactory factory = provider.GetFactory(json,
        typeof(FSTeiItemComposer).Assembly);
    // this is supplied to any component requiring it
    factory.ConnectionString = connectionString;

    // get the collector and the composer with key "default"
    IItemIdCollector collector = factory.GetItemIdCollector()
        ?? throw new InvalidOperationException("No collector");
    IItemComposer composer = factory.GetComposer("default")
        ?? throw new InvalidOperationException("No composer");

    // required by filters getting data from the database
    composer.Context.Repository = repository;
    // optionally, set composer.Logger to get warnings

    // compose each item with its parts
    composer.Open();
    foreach (string id in collector.GetIds())
    {
        IItem? item = repository.GetItem(id, true);
        if (item != null) composer.Compose(item);
    }
    composer.Close();
}
```

You can also use the components directly, without any configuration, composer, or database. This is useful for testing, or when you need the rendition of a single object:

```cs
using Cadmus.Core;
using Cadmus.Export;
using Cadmus.Export.ML.Renderers;
using Fusi.Tools.Data;
using Proteus.Rendering;
using Proteus.Rendering.Filters;

static string RenderItem(IItem item)
{
    // build a linear tree from the base text and its layers
    TreeNode<ExportedSegment>? tree = new CadmusTextTreeBuilder(
        new TokenTextPartFlattener()).Build(item);
    if (tree == null) return "";

    // filter the tree
    tree = new BlockLinearTextTreeFilter().Apply(tree, item);

    // render it
    return new TeiAppLinearTextTreeRenderer().Render(tree,
        new CadmusRendererContext { Source = item }) ?? "";
}
```

For previews, use `CadmusPreviewer`, which just requires a factory and a repository.

## Adding Assemblies

The factory finds components by their tag in a set of assemblies. Those with generic components are [already registered](config#available-components). To use components from other assemblies, like your own, write a factory provider:

```cs
using Cadmus.Export.Config;
using Cadmus.Export.ML;
using Fusi.Microsoft.Extensions.Configuration.InMemoryJson;
using Fusi.Tools.Configuration;
using Microsoft.Extensions.Hosting;
using System.Reflection;

[Tag("rendering-factory-provider.my-project")]
public sealed class MyRenderingFactoryProvider :
    ICadmusRenderingFactoryProvider
{
    public CadmusRenderingFactory GetFactory(string profile,
        params Assembly[] additionalAssemblies)
    {
        Assembly[] assemblies =
        [
            // this assembly: your own components
            typeof(MyRenderingFactoryProvider).Assembly,
            .. additionalAssemblies
        ];

        return new CadmusRenderingFactory(new HostBuilder()
            .ConfigureServices((_, services) =>
                CadmusRenderingFactory.ConfigureServices(
                    services, assemblies))
            .AddInMemoryJson(profile)
            .Build());
    }
}
```

When two components have the same tag, those from `Cadmus.Export` come first, then those from your assemblies, and finally the Proteus ones. Adding an assembly more than once has no effect; so, older providers explicitly adding the Proteus assemblies still work.

If your host application does not already add `Cadmus.Export.ML`, as the CLI tool does, add `typeof(FSTeiItemComposer).Assembly` too.

To use the provider in the CLI tool, publish its library with all its dependencies under a folder of the tool's [plugins](../../../tools/index#plugin-architecture) directory, and pass its tag to the command:

```ps1
./cadmus-tool render cadmus-sidon c:/users/me/desktop/config.json -p rendering-factory-provider.my-project
```

## Writing Components

### Common Rules

To be used in a configuration, a component must:

- be a concrete class with a parameterless constructor, implementing the interface of its type.
- be decorated with a `TagAttribute`, whose value is its unique identifier. This is the value of `Id` in the configuration.
- if it has options, implement `IConfigurable<TOptions>`, where `TOptions` is a class whose properties are read from `Options`. When there are no options in the configuration, the component gets a new instance of this class; so, its properties must have valid defaults.
- belong to an assembly [registered](#adding-assemblies) in the factory.

| component | interface | base class |
| --- | --- | --- |
| item ID collector | `IItemIdCollector` | |
| context supplier | `ICadmusRendererContextSupplier` | |
| text part flattener | `ITextPartFlattener` | |
| text tree filter | `ITextTreeFilter` | |
| text tree renderer | `ICadmusTextTreeRenderer` | `CadmusTextTreeRenderer` |
| JSON renderer | `IJsonRenderer` | `CadmusJsonRenderer`, or `MLJsonRenderer` for markup |
| text filter | `ITextFilter` | |
| item composer | `IItemComposer` | `ItemComposer` |

⚠️ Components are reused for all the items in a session. So, do not keep in a component any state related to a single item, unless you reset it each time; use the context instead.

### Context Supplier

Override `Supply` to add, change, or remove any metadata in the context's `Data`. The context's `Source` is the item. These metadata can be used in templates, or by any other component.

### Text Part Flattener

Override `Flatten` to return the whole text and the ranges of each fragment. In the text, lines must be separated by a single LF. In ranges:

- start and end are both inclusive.
- each fragment ID must have the form `TYPEID:ROLEID@INDEX` ([why](tei#identifiers)). Use `CadmusTextTreeBuilder.GetFragmentPrefixFor` to build it up to the index.

### Text Tree Filter

Override `Apply` to return a tree, either new or modified. The second argument is the source object (the item).

- to get the fragment linked to a node from its ID, use the static methods of `CadmusTextTreeBuilder`: `GetFragmentIdWithPrefix` gets the first fragment ID starting with a prefix, and `GetFragmentIndex` gets the index from a fragment ID.
- when creating new nodes from existing ones, keep their payloads, or the renderer will no longer be able to connect them to their annotations. Also, keep the `eol-tail` feature, or line ends will be lost.
- do not share the same payload object (`ExportedSegment`) among several nodes, unless you want any change to one of them to affect all the others. By default `TreeNode.Clone` copies nodes but _not_ their payloads, unless you pass it a function to clone them.
- use the features to pass data to the renderer.

To merge several versions of a text into a single tree, use `TreeNodeVersionMerger<ExportedSegment>` from `Fusi.Tools`, as the [apparatus parallel](components/text-tree-filters#apparatus-parallel) filter does.

### Text Tree Renderer

Derive from `CadmusTextTreeRenderer`, and implement `DoCadmusRender` to return a string from a tree and the context. The base class applies the text filters to your result.

This is a minimal version of the builtin [plain text renderer](components/text-tree-renderers#plain-text):

```cs
using Cadmus.Export;
using Cadmus.Export.Renderers;
using Fusi.Tools.Configuration;
using Fusi.Tools.Data;
using Proteus.Rendering;
using System.Text;

/// <summary>
/// Plain text renderer for linear trees.
/// Tag: <c>text-tree-renderer.my-project.txt-linear</c>.
/// </summary>
[Tag("text-tree-renderer.my-project.txt-linear")]
public sealed class TxtLinearTextTreeRenderer : CadmusTextTreeRenderer,
    ICadmusTextTreeRenderer
{
    protected override string DoCadmusRender(
        TreeNode<ExportedSegment> tree, CadmusRendererContext context)
    {
        StringBuilder text = new();
        tree.Traverse(node =>
        {
            if (node.Data != null)
            {
                text.Append(node.Data.Text);
                // end of line
                if (node.Data.HasFeature(ExportedSegment.F_EOL_TAIL))
                    text.AppendLine();
            }
            return true;
        });
        // separate each item from the next one
        text.AppendLine();
        return text.ToString();
    }
}
```

For an XML-based renderer, use `XmlTextTreeRendererOptions` (or derive your options from it) to share the same options of the builtin ones, and read the type of block from the context:

- key `block-type` of the context's `Data` is the block type, by default `default`.
- the block type is the key of the element's name in the `BlockElements` option.

To generate identifiers, always use the context: `context.MapSourceId("seg", sourceId)` returns the number for your source ID, creating it if it does not exist.

### JSON Renderer

Derive from `CadmusJsonRenderer`, and implement `DoRender` to return a string from the JSON code of a part or fragment. This also receives:

- the context, whose `Source` is the item.
- when called by a composer, the text tree built for the item; this is null for previews. Use it to link annotations to text.

In most cases, you do not need to write a renderer: just use the [XSLT-based one](components/json-renderers#xslt-json-renderer) with your script.

### Text Filter

Text filters are Proteus components (`Proteus.Core.Text.ITextFilter`). They receive an object and the context, and return an object. So, they can be used in any Proteus-based system. To access Cadmus-specific data, check if the context is a `CadmusRendererContext`.

### Item Composer

Derive from `ItemComposer` and implement:

- `EnsureWriter`, which creates the writer for a flow if it does not exist yet.
- `DoCompose`, which renders the item in `Context.Source`. Usually this calls `BuildTextTree` (flatten, build tree, apply tree filters), passes the tree to the renderer, and writes the result with `WriteOutput`.

If you need other targets than the file system, e.g. a database or a stream, derive from the abstract class of an existing composer, like `TeiItemComposer` or `TeiOffItemComposer`. In this case you just have to override `EnsureWriter` to create your own writers, and `Close` to close them.
