# Wiki Style Guide

Formatting guidelines for contributing to this wiki.

## Overview

This guide ensures consistency across all wiki pages.

## Page Structure

### Standard Template

```markdown
# Page Title

Brief description of the page.

## Overview

Detailed introduction to the topic.

## Main Content

### Subsection 1

Content here.

### Subsection 2

Content here.

## See Also

- [Related Page 1](Link)
- [Related Page 2](Link)

[← Back to Home](Home)
```

## Formatting Guidelines

### Headings

- Use `#` for page title (H1) - only one per page
- Use `##` for main sections (H2)
- Use `###` for subsections (H3)
- Don't skip heading levels

### Links

**Internal Wiki Links:**
```markdown
[Link Text](Page-Name)
```

**External Links:**
```markdown
[Link Text](https://example.com)
```

**Repository Links:**
```markdown
[Link Text](https://github.com/leonidas-esquire/RepoRescue-Showcase/blob/main/FILE.md)
```

### Code Blocks

Use triple backticks with language identifier:

````markdown
```python
def example():
    return "Hello"
```
````

### Tables

Use markdown tables with alignment:

```markdown
| Column 1 | Column 2 | Column 3 |
| :--- | :---: | ---: |
| Left | Center | Right |
```

### Lists

**Unordered:**
```markdown
- Item 1
- Item 2
  - Nested item
```

**Ordered:**
```markdown
1. First item
2. Second item
3. Third item
```

### Emphasis

- **Bold:** `**text**`
- *Italic:* `*text*`
- `Code:` `` `code` ``

## Best Practices

1. **Be concise** - Get to the point quickly
2. **Use examples** - Show, don't just tell
3. **Link liberally** - Connect related pages
4. **Keep updated** - Remove outdated information
5. **Test links** - Ensure all links work

## See Also

- [Contributing](Contributing) - General contribution guidelines
- [Site Map](Site-Map) - All wiki pages

[← Back to Home](Home)
