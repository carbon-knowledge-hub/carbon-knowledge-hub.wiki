## Headings

You can add subheadings to create hierarchies. To define a heading, you can use `#`. The number of hashtags determines the hierarchy of the heading and the following section.

```mdx
# Heading (only use one of these at the top of the page)

## Subheading 1 (in-page navigation)

### Smaller heading

## Subheading 2 (in-page navigation)

### Smaller heading

#### Smallest heading
```

The `##` heading will create an `h2` heading on the page, and will also be used to generate the side navigation. Each h2 heading can be linked to, so that specific sections can be shared. In this case `Subheading 1` and `Subheading 2` will be listed in the sidebar as clickable anchors. The `#` (h1) heading should only be used once for the top-level title of the factsheet.

**Note:** A heading should be preceded and succeeded by an empty line and the symbol (e.g. `#`) should be followed by a space and the heading text .

```mdx

Sample text

## Heading

Sample text

```

## Links

You can use internal and external links on all mdx pages. External links should contain a full address (including `https://`). The text inside the square brackets is the text that will be visible.

```mdx
This is an [external link](https://about.bnef.com/)
```

Internal links start with a `/`. Paths include everything that follows `.org`. Here is an example of a link to the factsheets listing:

```mdx
[factsheets](/factsheets)
```

## Lists

You can use unordered and ordered lists inside mdx pages.

Unordered list:

```mdx
- List item 1
- List item 2
- List item 3
```

Ordered list:

```mdx
1. List item 1
2. List item 2
3. List item 3
```

## Inline text styling

You can use bold text and italic text in mdx files using `*` and `**`.

```mdx
This is a text block with **bold** text and *italic* text.
```

## Custom components

You can use components (e.g. `KeyMessage` or `Image`) anywhere in the body text. Some components have opening (e.g. `<KeyMessage>`) and closing (e.g. `</KeyMessage>`) tags, others use self-closing tags (e.g. `<Image />`). Refer to the [factsheets](./Adding-factsheets) and basics wikis to see how each component works.

```mdx
export const metaData = {
  title: "Sample mdx page",
}

# Sample mdx page

Body text goes here.

<KeyMessage>
Key message text goes here.
</KeyMessage>

More body text goes here.
```