---
title: AL Code Navigation in Visual Studio Code
description: Learn how to find AL symbols in your project and downloaded dependencies, open their definitions, and use available code as context for GitHub Copilot.
author: SusanneWindfeldPedersen
ms.date: 12/18/2026
ms.update-cycle: 1095-days
ms.topic: concept-article
ms.author: solsen
ms.collection: get-started
ms.reviewer: solsen
ai-usage: ai-assisted
---

# AL code navigation

Find AL objects and members in your project and downloaded dependencies without knowing which file contains them. In Visual Studio Code, use workspace symbol search to find a symbol, or use **Go to Definition** to follow a reference in your code. You can also use available code from a referenced app as context for GitHub Copilot.

## Find symbols in your project and dependencies

Open your AL project in Visual Studio Code. To search referenced apps, download their symbol packages by running **AL: Download symbols** from the **Command Palette**.

The `al.extendGoToSymbolInWorkspace.enabled` and `al.extendGoToSymbolInWorkspace.IncludeSymbolFiles` settings must both be `true` to use the extended search with dependency symbols. Both settings are enabled by default. Learn more about these settings and the search result limit in [AL Language extension configuration](devenv-al-extension-configuration.md).

1. Open an AL source file in your project.
2. Press <kbd>Ctrl</kbd>+<kbd>T</kbd> to open workspace symbol search.
3. Enter an object or member name, such as `Customer`.
4. Select the matching symbol to open its definition.

The search covers your project and its downloaded dependencies, not every app installed in a Business Central environment. If an expected symbol is missing, check your project's dependencies and download symbols again.

## Use referenced AL code as Copilot context

You can use code from an app's downloaded symbols to ask GitHub Copilot about a dependency. This procedure requires GitHub Copilot access in Visual Studio Code.

1. Find and open the referenced AL object by using workspace symbol search.
2. In the editor, select the code that you want Copilot to consider.
3. Open the **Chat** view.
4. Enter `#selection` and your question in the chat input.
5. Review the attached context, and then send the prompt.

For example, ask Copilot to explain the selected procedure and suggest how to call it from your extension. Review its answer against the available AL declarations.

This workflow uses the code available in the editor. It doesn't bypass the publisher's resource exposure policy or reveal implementation code that isn't exposed. Learn more about attaching context in [Add context to chat](https://code.visualstudio.com/docs/chat/copilot-chat-context).

## Go to a symbol's definition

The **Go to Definition** feature navigates to the source of a type and opens the result in a new tab. You can use the `F12` shortcut key or right-click and select the **Go to Definition** feature from the right-click menu. The **Go to Definition** feature opens the source in the `.dal` format that contains the base application code. For example, the base application code might contain table metadata and application methods. In the following illustration, the Address type and the HasAddress type open the `Customer.dal` file and locate the reference code of those types by using the **Go To Definition** feature.

:::image type="content" source="media/F12.gif" alt-text="Animation showing F12 opening a referenced AL object's definition.":::

With **Go to Definition**, you can step into the referenced code and set breakpoints on the external code and base application code. Learn more in [Debugging in AL](devenv-debugging.md).

The publisher's `resourceExposurePolicy` determines which source code is available for a referenced extension. The `includeSourceInSymbolFile` property controls whether its symbol package includes source code. For example, if extension A references extension B, A can use B's exposed symbols even when B doesn't include implementation code in the symbol file. To view B's implementation code from the downloaded symbol file, B must include that source code. Learn more in [Resource exposure policy setting](devenv-security-settings-and-ip-protection.md).

### Navigate between symbols in dependencies

**Go to Definition** resolves sources from the downloaded application dependency. You can navigate from within a symbol source file (.dal) to another symbol source file. For example, you can use **Go to Definition** from the `Customer` source DAL file in the Base App to the `Customer List` DAL source also defined in the Base App.

The following conditions apply:

- **Go to Definition** is forward only. It's due to how Visual Studio Code handles preview documents (DAL files). There's no backward navigation support for preview files within Visual Studio Code. This means that if you navigate from your AL file to the `Customer` DAL source, and from there to the `Customer List` DAL source, and you issue a backward navigation (<kbd>Alt</kbd>+Left arrow), you'll get back to the AL file and not what you would have expected; the `Customer` DAL source.

- Transitive references can only be resolved if the symbol app that defines the reference is a dependency on the project that contains the entry point for the **Go to Definition** symbol. For example, assume that you are in `HelloWorld.al` and want to **Go to Definition** on the `Car` table defined in the `Car.app`, which is a dependency on your app. Then navigation will open the `CarTable.dal` preview file. And assume that from here you want to **Go to Definition** on `CarDistributor` table defined in the `CarDistributor.app`, which is a dependency on `Car.app`, but *not* a dependency on the `HelloWorld.app`. In this case, the source code **Go to Definition** won't work.

Learn more about code navigation in Visual Studio Code in [Code navigation](https://code.visualstudio.com/docs/editor/editingevolved).

## Related information  

[Developing extensions in AL](devenv-dev-overview.md)  
[JSON files](devenv-json-files.md)  
[Debugging in AL](devenv-debugging.md)  
[AL code actions](devenv-code-actions.md)  
[AL LSP for AI agents and editors](devenv-al-tool.md#al-lsp)  
