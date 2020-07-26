# Overview

Content type about category.

## Category fiells

- title
- slug
- description
- articles

## Field item

### title

- Type: `Text`

### slug

- Type: `UID`

### description

- Type: `Text`

### Articles

- Type: `Relation`
- Relation: `Articles` 
  - Category(articles) => Article(category)   : `1 : n`

