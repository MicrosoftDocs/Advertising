---
title: "Update your UET tags to the new syntax"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-conversions-uet"
source_topic: "hlp_BA_CONC_UETv2SyntaxUpdate_2"
description: "Learn why you should update your UET tags to our new syntax, and how to do it."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Update your UET tags to the new syntax

> [!NOTE]
> Don't know what UET is? Check out [What is UET and how can it help me?](<hlp_BA_CONC_UETv2WhatIsTag.md>)

We have updated the syntax of JavaScript UET tags. We recommend that you update any existing UET tags in your website's code to take advantage of the new syntax.

## Benefits of using the new syntax

The new syntax:

- Automatically URL-encodes (percent encoding) your parameter values, ensuring your URLs are not mistranslated.

- Supports single-page application (SPA) websites.

- Lets you set page-level parameters for any compatible UET event on your webpage.

- Has parameter names that are easy to understand, helping you organize and manage them.

## What's different in the updated tags?

1. The event action parameter is now required in both custom event and variable revenue UET tags, and this parameter appears first in both cases.

2. The JavaScript parameter names for custom events and variable revenue are now easier to understand:

| Old syntax | New syntax |
| --- | --- |
| ea | event |
| ec | event\_category |
| el | event\_label |
| ev | event\_value |
| gv | revenue\_value |
| gc | currency |

## Comparing the syntaxes

**Old syntax (custom event)**:

```
<script>  
								
   window.uetq = window.uetq || [];  

   window.uetq.push ({'ec': 'Replace_with_Event_Category', 'ea': 'Replace_with_Event_Action', 'el': 'Replace_with_Event_Label', 'ev': 'Replace_with_Event_Value'});  

</script>
```

**New syntax (custom event)**:

```
<script>  
								
   window.uetq = window.uetq || [];  

   window.uetq.push ('event', 'Replace_with_Event_Action', {'event_category': 'Replace_with_Event_Category', 'event_label': 'Replace_with_Event_Label', 'event_value': 'Replace_with_Event_Value'});  

</script> 
```

**Old syntax (variable revenue)**:

```
<script>  
								
   window.uetq = window.uetq || [];  

   window.uetq.push ({'gv': 'Replace_with_Revenue_Value', 'gc': 'Replace_with_Currency_Code'});  

</script>
```

**New syntax (variable revenue)**:

```
<script>  
								
   window.uetq = window.uetq || [];  

   window.uetq.push ('event', '', {'revenue_value': 'Replace_with_Revenue_Value', 'currency': 'Replace_with_Currency_Code'});  

</script>
```

## Examples

**Tracking all four custom event types**:

```
<script>  
								
   window.uetq = window.uetq || [];  

   window.uetq.push ('event', 'Contoso_Event_Action', {'event_category': 'Contoso_Event_Category', 'event_label': 'Contoso_Event_Label', 'event_value': 'Contoso_Event_Value'});  

</script> 
```

**Not tracking event action, but tracking the other three event types** (note that 'event' remains with its value empty):

```
<script>  
								
   window.uetq = window.uetq || [];  

   window.uetq.push ('event', '', {'event_category': 'Contoso_Event_Category', 'event_label': 'Contoso_Event_Label', 'event_value': 'Contoso_Event_Value'});  

</script> 
```

**Only tracking event action** (note that the other, unnecessary event types have been removed):

```
<script>  
								
   window.uetq = window.uetq || [];  

   window.uetq.push ('event', 'Contoso_Event_Action', {}); 

</script> 
```

## Get more info

- [Everything you need to know about setting up UET](<hlp_BA_CONC_UET_Setup_Master.md>)

- [How to track custom events with UET](<hlp_BA_CONC_UETv2CustomEvent.md>)

- [How to report variable revenue with UET](<hlp_BA_CONC_UETv2RevenueVariables.md>)
