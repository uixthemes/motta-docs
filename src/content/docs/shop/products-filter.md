---
title: 'Products filter'
description: 'Add the Motta Products Filter widget to your catalog sidebar and configure filters by price, rating, categories, brands, attributes, color, and size.'
---

The **Motta - Products Filter** widget lets visitors narrow down products on your catalog pages (shop, category, and tag pages) without leaving the page. You add the widget once, then build a filter list with the fields you want — price, rating, categories, and so on.

## Add the widget

Go to **Appearance → Widgets**, then drag the **Motta - Products Filter** widget into the **Catalog Sidebar** or **Catalog Filter Sidebar**.

![Motta - Products Filter widget added to the Catalog Sidebar](../../../assets/images/product-filters-widget.png)

:::note
The widget works on catalog pages only. It doesn't show on single product pages.
:::

## Filter options

Below the filter list, the widget has a few options that control how filtering behaves.

![Products Filter options with AJAX and instant filtering settings](../../../assets/images/products-filter-options.png)

- **Use ajax for filtering** - turn on AJAX for filtering helps you avoid reloading the whole page when filtering
- **Filtering products instantly (no buttons required)** - turn on this option for filtering products instantly without clicking a filter button.
- **Update URL** - update URL to the browser without reloading the page

## Filter fields

Each item in the filter list is one field visitors see in the sidebar. To add one, click to add a new item and set **Filter By** to the data you want to filter on.

### Filter by Price

Shows a price range picker so visitors can show products within a budget.

![Price filter with a price slider on the catalog page](../../../assets/images/filter-by-price-slider.png)

Set up the field with these options:

![Price filter options with the Ranges display type](../../../assets/images/filter-by-price-ranges-options.png)

- **Filter By** - select Price
- **Display Type** - select Ranges
- **Ranges** - each range on a line, separate by the - symbol. Do not include the currency symbol. Example:
  - 10-19
  - 50-99
  - 100-199
  - 200 +

### Filter by Rating

Shows star ratings so visitors can only show products at or above a rating.

![Rating filter on the catalog page](../../../assets/images/filter-by-rating.png)

![Rating filter options](../../../assets/images/filter-by-rating-options.png)

- **Filter By** - select Rating

### Filter by Categories

Shows the product categories you've created, so visitors can browse one category at a time.

![Category filter on the catalog page](../../../assets/images/filter-by-categories.png)

![Category filter options](../../../assets/images/filter-by-categories-options.png)

- **Filter By** - select Product Categories

### Filter by Brands

Shows your product brands as a filter list. Create the brands first in **Products → Attributes**.

![Brand filter on the catalog page](../../../assets/images/filter-by-brands.png)

![Brand filter options](../../../assets/images/filter-by-brands-options.png)

- **Filter By** - select Product Brands

### Filter by Attributes

Shows any WooCommerce product attribute as a filter. Use this for attributes that aren't color or size.

![Attribute filter on the catalog page](../../../assets/images/filter-by-attributes.png)

![Attribute filter options](../../../assets/images/filter-by-attributes-options.png)

- **Filter By** - select Attributes
- **Attribute** - select an attribute you want to filter. You can go to **Products → Attributes** to manager your attributes.

### Filter by Color

Shows color swatches for a color attribute. Visitors click a color to filter.

![Color filter on the catalog page](../../../assets/images/filter-by-color.png)

![Color filter options with Display Type set to Auto](../../../assets/images/filter-by-color-options.png)

- **Filter By** - select Attributes
- **Attribute** - select Color
- **Display Type** - select Auto

#### Set up the color attribute

The color filter needs a color attribute first. Follow the steps below:

1. Install and Activate **WCBoost – Variation Swatches** plugin
2. Go to **Products → Attributes** create a new atrribute and select Type is color

![Creating a new attribute with Type set to color](../../../assets/images/create-color-atrribute.png)

1. Go to **Products → Attributes → Color** click Configure terms

![Color attribute terms screen](../../../assets/images/color-attribute-edit.png)

1. Hover an item and click edit

![Edit link on a color attribute term](../../../assets/images/edit-color-attribute.png)

1. Select a color you want

![Color picker on a color attribute term](../../../assets/images/select-color-attribute.png)

### Filter by Size

Shows sizes as filter options. Visitors click a size to filter.

![Size filter on the catalog page](../../../assets/images/filter-by-size.png)

![Size filter options with Display Type set to Auto](../../../assets/images/filter-by-size-options.png)

- **Filter By** - select Attributes
- **Attribute** - select Size
- **Display Type** - select Auto

#### Set up the size attribute

The size filter needs a size attribute first. Follow the steps below:

1. Install and Activate **WooCommerce Variation Swatches Pro** plugin that is included in the theme
2. Go to **Products → Attributes** create a new atrribute and select Type is label

![Creating a new attribute with Type set to label](../../../assets/images/create-size-atrribute.png)

## Next steps

- Learn how to control the catalog pages in [Control Shop Display](../shop/).
- Set up your product attributes in **Products → Attributes** in your WordPress dashboard.
