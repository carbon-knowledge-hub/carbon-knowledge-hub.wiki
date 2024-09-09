To add a factsheet you will have to first go to the [factsheets directory](../tree/main/pages/factsheets) and add a new file under `Add file > Create new file`.

## Naming factsheets

The name of your factsheet should follow these rules:

* Add a `.mdx` extension
* Use only lowercase letters a-z
* Replace spaces with hyphens
* Don't use special characters (e.g. `',.`)

So if your factsheet has the title "Sample Factsheet", the name of the file should be `sample-factsheet.mdx`.

## Editing a factsheet

To edit a factsheet click on the pencil button in the upper right corner.

## Basic factsheet template

Once you have named your file, you can add the following template to get started with the content for the factsheet:

```mdx
---
title: Title
description: Description for SEO (max. 300 characters)
tags:
  - Tag 1
  - Tag 2
marketType:
  - Market 1
  - Market 2
organizationType:
  - Organization type 1
  - Organization type 2
  - Organization type 3
level: intermediate
date: 2024-01-20
publish: true
---

# Title (should be the same as title in metaData)

Main text goes here.
```

## Essential `metaData`

**Not all meta data is required.** Every factsheet should however contain at least a `title`, `description`, and a `level`. The minimum `metaData` should therefore look like this:

```mdx
---
title: Title
description: Description for SEO (max. 300 characters)
level: intermediate
---
```

Adding information for tags, market type, and organization type will however help with the filtering on the factsheets listing page, so it is recommended to add this information for every factsheet. An additional optional parameter is available. The `publish` option accepts either `true` or `false` and determines if the factsheet is visible on the website. 

**Note**: The `publish` values should be specified without quotation marks.

The date should be specified in the YYYY-MM-DD format.

## Editing `metaData`

You can edit metaData elements, and add additional tags, market types, as well as organization types. Note that if you want to use `:` in text you will need to wrap the text in quotation marks. If you are not using `:` in the text, you can leave out the quotation marks.

```mdx
---
title: Title
description: Description for SEO (max. 300 characters)
tags:
  - Tag 1
  - Tag 2
  - Tag 3
  - Tag 4
  - Tag 5
  - Tag 6
marketType:
  - Market 1
  - Market 2
  - Market 3
organizationType:
  - Organization type 1
  - Organization type 2
level: intermediate
publish: true
---
```

**Note** that with this format for metadata indentation and white space matter. This means that the list elements under `marketType`, `organizationType`, and `tags` should align to the left and be indented by two spaces. You can check metadata validity by switching to the `preview` tab in the github editor. If the metadata is shown in a table everything is ok, if it is shown as a code block, it is invalid.

You can also delete entire blocks of `metaData` if necessary. If you don't have any organization types, you can remove the whole `organizationType` block from metaData like so:

```mdx
---
title: Title
description: Description for SEO (max. 300 characters)
tags:
  - Tag 1
  - Tag 2
marketType:
  - Market 1
  - Market 2
level: intermediate
---
```

This applies to tags, as well as market type. Adding information for tags, market type, and organization type will however help with the filtering on the factsheets listing page, so it is recommended to add this information for every factsheet.

## Optional `metaData` for Basics

In addition to the metaData listed above, the Basics have an `order` parameter. `Order` accepts a number and enables the order in which the basics get listed.

```mdx
---
title: Title
description: Description for SEO max. 300 characters
tags:
  - Tag 1
  - Tag 2
marketType:
  - Market 1
  - Market 2
level: intermediate
order: 1,
---
```

## Components

You can read more about components in mdx files in the [MDX wiki](./Editing-MDX-files).

### `KeyMessage`

The `KeyMessage` component can be used to display a box with key information for a factsheet.


`KeyMessage` is a component with an opening and closing tag. The text between these tags can be formatted the same way as all other text on the page. Dictionary words in this text will also be highlighted like anywhere else on the page.

```mdx
<KeyMessage>
This is the key message text.
</KeyMessage>
```

### `Image`

The `Image` component can be used to display an optimized image.

`Image` uses a self-closing tag with an `src=""` attribute that contains the name of the image.

```mdx
<Image src="sample-image.png" />
```
Images are rendered by default with an aspect ratio of 3:2. If the aspect ratio is unknown, please add `ratio={0}`.

```mdx
<Image src="sample-image.png" ratio={0} />
```
Here is an example of an image with a 16:9 aspect ratio:

```mdx
<Image src="sample-image.png" ratio={16/9} />
```

**Note** that in order to use an image with the image component, you will have to [upload the image](../upload/main/images) to the [images folder](../tree/main/images). Image names should follow the following rules:

* Image names **must be unique**
* Use only lowercase letters
* Add explicit filetype extensions (`.jpg`, `.png`)
* use hyphens instead of spaces
* Do not use special characters (e.g. `',`)
