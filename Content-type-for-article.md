# Overview

Content type about article.

## Article fiells

- title
- slug
- description
- date
- content
- coverImage
- category
- tags
- user

## Field item

### title

- Type: `Text`

### slug

- Type: `UID`

### description

- Type: `Text`

### date

- Type: `Date`

### content

- Type: `Rich text`

### coverImage

- Type: `Media`

### category

- Type: `Relation`
- Relation: `Category` 
  - Article(category) => Category(articles) : `n : 1`

### tags

- Type: `Relation`
- Relation: `Tag` 
  - Article(tags) < = > Tag(articles): `n : n`

### author

- Type: `Relation`
- Relation: `User` 
  - Article(author) = > User  : `1 : 1`

