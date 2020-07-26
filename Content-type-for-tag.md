# Overview

Content type about tag.

## Tag fiells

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
  - Tag(articles) => Article(tags)   : `1 : 1`

