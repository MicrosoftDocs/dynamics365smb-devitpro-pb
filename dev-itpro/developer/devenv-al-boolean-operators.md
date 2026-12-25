---
title: Boolean operators
description: Description of the Boolean operators in AL for Business Central.
ms.reviewer: solsen
ms.topic: concept-article
ms.date: 12/25/2026
ms.update-cycle: 1095-days
ms.author: solsen
author: KennieNP
ms.custom: evergreen
ms.collection: get-started
ai-usage: ai-assisted
---

# Boolean (logical) operators

Logical operators can only be used with arguments that can be evaluated to a boolean. The result of a logical operation is a boolean. The following table shows the logical operators that are available in AL.

## Boolean operators

As the following table shows, the `not` operator is a unary prefix operator. This means that it takes only one argument and is placed in front of the argument. The `and`, `or`, and `xor` operators are binary infix operators; they take two arguments and are placed between the corresponding arguments.  

|Operator|Name|Expression|Resulting data type|  
|--------|----|----------|-------------------|  
|`not`|Logical negation|not bool|Boolean|  
|`and`|Logical and|bool1 and bool2|Boolean|  
|`or`|Logical or|bool1 or bool2|Boolean|  
|`xor`|Exclusive logical or|bool1 xor bool2|Boolean|  

## Evaluation of operands

The `and` and `or` operators evaluate both operands, even if the first operand already determines the result. If the second condition must only be evaluated when the first condition is true, use nested `if` statements.

```AL
// Raises an error if NoOfLines is 0, because the division is still evaluated.
if (NoOfLines <> 0) and (Total div NoOfLines > 100) then
    Message('The average is above 100.');

// The division is only evaluated if NoOfLines isn't 0.
if NoOfLines <> 0 then
    if Total div NoOfLines > 100 then
        Message('The average is above 100.');
```

## Related information

[AL operators](devenv-al-operators.md)  
[Arithmetic operators](devenv-al-arithmetic-operators.md)  
[Relational operators](devenv-al-relational-operators.md)  
