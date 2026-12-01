---
title: Test Pages for Automated Business Central Tests
description: Use test pages in AL to automate Business Central page interactions, access fields and parts, filter records, invoke actions, and navigate data.
ms.date: 11/30/2026
ms.topic: how-to
ms.assetid: 7f7961ce-7256-43e9-9dc5-7fd93e65ee3a
caps.latest.revision: 32
author: jswymer
ai-usage: ai-assisted
---

# Test pages

Use test pages in AL to automate tests that simulate user interactions with the application. You can:

- View or change the value of a field on a test page.
- View the data on page parts.
- View or change the value of a field on a subpage.
- Filter the data on a test page.
- Invoke page actions exposed by the test page.
- Navigate to different records.

## Open or handle a test page

You can open a test page directly or handle a page opened by application code:

- Declare a `TestPage` variable and open it by using one of these methods:
  - [OpenNew method](methods-auto/testpage/testpage-opennew-method.md)
  - [OpenEdit method](methods-auto/testpage/testpage-openedit-method.md)
  - [OpenView method](methods-auto/testpage/testpage-openview-method.md)
- Register a `PageHandler` or `ModalPageHandler` method with a test-page parameter in the test method's `HandlerFunctions` attribute. Then run application code that opens the corresponding page. Learn more in [Create handler methods](devenv-creating-handler-methods.md).
- Call the [Trap method](methods-auto/testpage/testpage-trap-method.md) before application code opens the corresponding nonmodal page. The matching page is attached to the test-page variable when it opens. Use a `ModalPageHandler` for modal pages.

> [!NOTE]
> Choose the test method's [TransactionModel attribute](attributes/devenv-transactionmodel-attribute.md) to match the scenario. `AutoRollback` rolls back the test transaction, whereas `AutoCommit` commits it. With `None`, each test-page call has its own transaction. Configure [test-runner isolation](properties/devenv-testisolation-property.md) when committed changes must also be rolled back.

> [!NOTE]
> Test methods and code on test pages run on the [!INCLUDE[prod_short](includes/prod_short.md)] Server instance, even though they simulate client interactions.

Learn more about the AL methods available on test pages in [TestPage data type](methods-auto/testpage/testpage-data-type.md).

## Access fields on test pages

Access fields on a test page by using dot notation. For example, if a test page variable named `CustomerCard` represents the **Customer Card** page, use `CustomerCard.Name` to access its **Name** field.

These fields are instances of the [TestField data type](methods-auto/testfield/testfield-data-type.md), so you can use the corresponding AL methods to work with them. To assign the value of the **No.** field to a variable named `CustNo`, write `CustNo := CustomerCard."No.".Value` in your code. To write a value in the **Address** field, use `CustomerCard.Address.Value := '192 Market Square'`.

## Access page parts and subpages

Access page parts and subpages on a test page by using dot notation.

These are instances of the [TestPart data type](methods-auto/testpart/testpart-data-type.md), so you can use the corresponding AL methods to work with them.

For example, compare the **No.** field on the **Customer Card** page with the **No.** field on its sales-history FactBox. The following fragment assumes that `CustomerCard` is an open `TestPage "Customer Card"` variable positioned on a customer record. `SalesHistSelltoFactBox` is the part control's name, not the name of its page object.

```al
if CustomerCard."No.".Value <> CustomerCard.SalesHistSelltoFactBox."No.".Value then
    Error('Page part data is not updated.');
```

## Filter data on test pages

Use the AL methods on the [TestFilter data type](methods-auto/testfilter/testfilter-data-type.md) to filter the data available on a test page. For example, filter the **Customer List** page by a range of values in the **No.** field. This fragment assumes that `CustomerList` is an open `TestPage "Customer List"` variable.

```al
CustomerList.Filter.SetFilter(CustomerList.Filter."No.", '20000..30000');
```

## Invoke actions on test pages

Access page actions exposed by the test page by using dot notation. Call the [Invoke method](methods-auto/testaction/testaction-invoke-method.md) to invoke an action.

Actions are instances of the [TestAction data type](methods-auto/testaction/testaction-data-type.md). Use `TestAction.Enabled()` and `TestAction.Visible()` to inspect an action's state. These methods don't change that state. Invoking a disabled action doesn't execute it.

Use the [Yes](methods-auto/testpage/testpage-yes-method.md), [No](methods-auto/testpage/testpage-no-method.md), [OK](methods-auto/testpage/testpage-ok-method.md), or [Cancel](methods-auto/testpage/testpage-cancel-method.md) method to retrieve the corresponding system action when it's available. Then call `Invoke` to execute it. For example, use `CustomerCard.OK().Invoke()` to invoke an available **OK** action.

## Navigate among records

To simulate moving to different items on a list page or to different records on a card page, use one of these navigation methods:

- [Next method](methods-auto/testpage/testpage-next-method.md)
- [Previous method](methods-auto/testpage/testpage-previous-method.md)
- [First method](methods-auto/testpage/testpage-first-method.md)
- [Last method](methods-auto/testpage/testpage-last-method.md)
- [GoToRecord method](methods-auto/testpage/testpage-gotorecord-method.md)
- [GoToKey method](methods-auto/testpage/testpage-gotokey-method.md)
- [FindFirstField method](methods-auto/testpage/testpage-findfirstfield-method.md)
- [FindNextField method](methods-auto/testpage/testpage-findnextfield-method.md)
- [FindPreviousField method](methods-auto/testpage/testpage-findpreviousfield-method.md)

Navigation operates within the page's current dataset and filters. `GoToRecord` requires a record from the page's source table. `GoToKey` requires values for all primary-key fields. Filter large datasets before searching.

## Related information

[Testing the application overview](devenv-testing-application.md)  
[Test the advanced sample extension](devenv-extension-advanced-example-test.md)  
