---
title: "Dynamic text: Capitalization of the keyword placeholder"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_CONC_AboutParametersKeyWord"
description: "You can use the {KeyWord} placeholder to make your ad title, ad text, and display URL display keywords that match, or closely match, the search queries or other input."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Dynamic text: Capitalization of the keyword placeholder

You can use the ` {KeyWord} ` placeholder to make your ad title, ad text, and display URL display keywords that match, or closely match, the text that a customer types. Write your ad, and then insert the ` {KeyWord} ` placeholder where you want the keyword to appear. However, the way you capitalize ` {KeyWord} ` determines how the words in the keyword are capitalized in your ad.

## {KeyWord} capitalization options

Capitalization options for keyword placeholders help you to make sure your ad always looks great to your customers.

Suppose your business delivers fresh fruit and vegetables that customers order online, and you want each keyword to be capitalized in your ad title no matter how a person types it in a Bing, AOL, or Yahoo search. Capitalizing the placeholder as ` {KeyWord} ` makes "fresh fruit", "Fresh fruit", and even "FRESH fruit" always appear in your ad title as "Fresh Fruit".

Here's how several ad titles change based on the capitalization options you select for the ` {KeyWord} ` placeholder.

> [!IMPORTANT]
> The capitalization options apply only to the ad title, ad description, and display URL, and to campaigns and ad groups running in the following languages: English, French, Spanish, Italian, Portuguese, Danish, Finnish, Norwegian, and Swedish.

| Example | Placeholder | What it does | Final ad text |
| --- | --- | --- | --- |
| Search query: "fresh fruit" | **Placeholder:** <p>{KeyWord} or {KEYWORD}</p> | **What it does:** <p>Capitalizes the first letter of each word in the keyword</p> | **Final ad text**: "Order Fresh Fruit today" |
| Search query: "Fresh Fruit" | **Placeholder:** <p>{keyword}</p> | **What it does:** <p>Changes the first letter of each word to lowercase</p> | **Final ad text**: "Order fresh fruit today" |
| Search query: "fresh fruit" | **Placeholder:** <p>{Keyword}</p> | **What it does:** <p>Capitalizes the first letter of the first word in the keyword</p> | **Final ad text**: "Order Fresh fruit today" |
| Search query: "Dayton, oh" | **Placeholder:** <p>{KeyWORD}</p> | **What it does:** <p>Capitalizes the first letter of the first word and all the letters of the last word in the keyword</p> | **Final ad text**: "Fun events in Dayton, OH" |
| Search query: "sony laptops" | **Placeholder:** <p>{KEYWord}</p> | **What it does:** <p>Capitalizes all the letters of the first word in the keyword and first letter in the second word</p> | **Final ad text**: "Get deals on SONY Laptops" |

Microsoft Advertising policies specify that you can't have more than one fully capitalized word in your ad title or ad text. For example, you can say "Order FRESH fruit today" but not "Order FRESH fruit TODAY." For more info, go to our article [Introduction to Microsoft Advertising Network Policies](<policies/hlp_BA_CONC_Policy_Introduction.md>), and in "Ad content and style policies" for your country or region, select the section on capitalization.

For information on the other types of dynamic text supported by Microsoft Advertising, see [Automatically customize your ads with dynamic text parameters](<hlp_BA_CONC_AboutParameters.md>).

> [!NOTE]
> Want expert advice on your ads? [Schedule a no-cost session with a personal Microsoft Advertising consultant](<https://go.microsoft.com/fwlink/?LinkId=837456>)
