These are the concepts and relations that need to be accounted for in our annotation.

# OWL Classes (Concepts)

1. Graphological form (segment)
  - A graphological form or segment has a start/offset and an end index. Graphological forms may overlap in different ways.
2. Lexicogrammatical Form
  - A lexicogrammatical form is always associated with a graphological form. It has systemic features and other user-specified values. For any given text, lexicogrammatical forms are partially ordered and partially structured.
3. Semantic Form
  - A semantic form is always associated with a lexicogrammatical form. For any given text, semantic forms are partially structured, but not ordered.

# OWL Properties (Relations)

## Syntactic Structure
  - hasParent/hasChild
  - hasSibling (hasParent o hasChild)
    - hasNext/hasPrevious

## Rank Structure
  - constitutes/hasConstituent
    - initiates/hasInitial
    - finalizes/hasFinal
  - follows/hasFollower (initiates/finalizes o hasConstituent not Self)
    - succeeds/hasSubsequent
  - hasAssociate

## Dependency Structure
  - hasDependent/hasDominant