---
title: "Example custom events for e-commerce customers"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-conversions-uet"
source_topic: "hlp_BA_PROC_UET_ExampleEventsEcommerce"
description: "The following examples show the UET tag modification recommended for various scenarios and page types."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Example custom events for e-commerce customers

Customers who have a Microsoft Merchant Center account and use Product ads need to update their UET tag so that their website sends transaction and product data as users interact with it. This data can be used for conversion goals (e.g., custom events or product goal conversions) and targeting features (e.g., dynamic remarketing and more powerful future Microsoft Advertising features).

The following examples show the UET tag modification recommended for various scenarios and page type:

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Homepage</summary>

Set the **ecomm\_pagetype** property to 'home' on your homepage.

```
<script>
	window.uetq = window.uetq || [];
	window.uetq.push('event', '', {
		'ecomm_pagetype': 'home'
		}
	);
</script>
					
```

</details>

<details>
<summary>Category browse page</summary>

Set **ecomm\_category** to the category ID, **ecomm\_prodid** to the product ID, and **ecomm\_pagetype** to 'category'.

```
<script>	
	window.uetq = window.uetq || [];
	window.uetq.push('event', '', {
		'ecomm_category': 'REPLACE_WITH_CATEGORY_ID', 
		'ecomm_prodid': ['REPLACE_WITH_PRODUCT_ID', 'REPLACE_WITH_PRODUCT_ID', …],
		'ecomm_pagetype': 'category'
		}
	);
</script>	
```

</details>

<details>
<summary>Search results page</summary>

Set **ecomm\_query** to the search term, **ecomm\_prodid** to the product ID, and **ecomm\_pagetype** to 'searchresults'.

```
<script>	
	window.uetq = window.uetq || [];
	window.uetq.push('event', '', {
		'ecomm_query': 'REPLACE_WITH_SEARCH_TERM',
		'ecomm_prodid': ['REPLACE_WITH_PRODUCT_ID', 'REPLACE_WITH_PRODUCT_ID', …],
		'ecomm_pagetype': 'searchresults'
		}
	);
</script>	
```

</details>

<details>
<summary>Product display page</summary>

Set **ecomm\_prodid** to the product ID and **ecomm\_pagetype** to 'product'.

```
<script>	
	window.uetq = window.uetq || [];
	window.uetq.push('event', '', {
		'ecomm_prodid': ['REPLACE_WITH_PRODUCT_ID'], 
		'ecomm_pagetype': 'product'
		}
	);
</script>	
```

</details>

<details>
<summary>Add to cart event</summary>

Usually, the add to cart event will happen on the product display page and in this case, **ecomm\_pagetype** should be set to 'product'. However, if the event is happening on other pages, then that page type should be mentioned.

The **ecomm\_totalvalue** field captures the total sales price of all items added. For example, if 2 boxes of paint were added, then the field should capture the sum of the sales price of both boxes. The **revenue\_value** field captures the value if reporting conversions are based on this event. In most cases, **revenue\_value** and **ecomm\_totalvalue** would be the same. However, having 2 fields provides flexibility to define multiple conversion goals with different values.

```
<script>	
	window.uetq = window.uetq || [];
	window.uetq.push('event', 'add_to_cart', { 
		'ecomm_prodid': ['REPLACE_WITH_PRODUCT_ID', 'REPLACE_WITH_PRODUCT_ID', …], 
		'ecomm_pagetype': 'REPLACE_WITH_PAGETYPE',
		'ecomm_totalvalue': REPLACE_WITH_TOTAL_PURCHASE_PRICE,
		'revenue_value': REPLACE_WITH_VALUE_FOR_CONVERSION_REPORTING,
		'currency': 'REPLACE_WITH_CURRENCY',
		'items': [ 
		    { 
		      'id': 'REPLACE_WITH_PRODUCTID', 
		      'quantity': REPLACE_WITH_QUANTITY, 
		      'price': REPLACE_WITH_SELLING_PRICE 
		    }, 
		    { 
		      'id': 'REPLACE_WITH_PRODUCTID', 
		      'quantity': REPLACE_WITH_QUANTITY, 
		      'price': REPLACE_WITH_SELLING_PRICE 
		    } 
		  ] 
		}
	);
</script>	
```

</details>

<details>
<summary>Shopping cart page</summary>

Set **ecomm\_prodid** to the product ID, **ecomm\_pagetype** to 'cart', **ecomm\_totalvalue** to the total purchase price, **revenue\_value** to the same value as **ecomm\_totalvalue** in most cases or a different value if you are tracking variable revenue based on a conversion goal, **currency** to the type of currency, and **item.id**, **item.quantity**, and **item.price** to the respective ID, quantity, and price for that item.

```
<script>	
	window.uetq = window.uetq || [];
	window.uetq.push('event', '', { 
		'ecomm_prodid': ['REPLACE_WITH_PRODUCT_ID', 'REPLACE_WITH_PRODUCT_ID', …], 
		'ecomm_pagetype': 'cart',
		'ecomm_totalvalue': REPLACE_WITH_TOTAL_PURCHASE_PRICE,
		'revenue_value': REPLACE_WITH_VALUE_FOR_CONVERSION_REPORTING,
		'currency': 'REPLACE_WITH_CURRENCY',
		'items': [ 
		    { 
		      'id': 'REPLACE_WITH_PRODUCTID', 
		      'quantity': REPLACE_WITH_QUANTITY, 
		      'price': REPLACE_WITH_SELLING_PRICE 
		    }, 
		    { 
		      'id': 'REPLACE_WITH_PRODUCTID', 
		      'quantity': REPLACE_WITH_QUANTITY, 
		      'price': REPLACE_WITH_SELLING_PRICE 
		    } 
		  ] 
		}
	);
</script>	
```

</details>

<details>
<summary>Order confirmation page</summary>

Set **transaction\_id** to the transaction ID, **ecomm\_prodid** to the product ID, **ecomm\_pagetype** to 'purchase', **ecomm\_totalvalue** to the total purchase price, **revenue\_value** to the same value as **ecomm\_totalvalue** in most cases or a different value if you are tracking variable revenue based on a conversion goal, **currency** to the type of currency, and **item.id**, **item.quantity**, and **item.price** to the respective ID, quantity, and price for that item.

```
<script>	
	window.uetq = window.uetq || [];
	window.uetq.push('event', 'purchase', { 
		'transaction_id': 'REPLACE_WITH_TRANSACTION_ID',
		'ecomm_prodid': ['REPLACE_WITH_PRODUCT_ID', 'REPLACE_WITH_PRODUCT_ID', …], 
		'ecomm_pagetype': 'purchase',
		'ecomm_totalvalue': REPLACE_WITH_TOTAL_PURCHASE_PRICE,
		'revenue_value': REPLACE_WITH_VALUE_FOR_CONVERSION_REPORTING,
		'currency': 'REPLACE_WITH_CURRENCY',
		'items': [ 
		    { 
		      'id': 'REPLACE_WITH_PRODUCTID', 
		      'quantity': REPLACE_WITH_QUANTITY, 
		      'price': REPLACE_WITH_SELLING_PRICE 
		    }, 
		    { 
		      'id': 'REPLACE_WITH_PRODUCTID', 
		      'quantity': REPLACE_WITH_QUANTITY, 
		      'price': REPLACE_WITH_SELLING_PRICE 
		    } 
		  ] 
		}
	);
</script>	
```

</details>

</div>
