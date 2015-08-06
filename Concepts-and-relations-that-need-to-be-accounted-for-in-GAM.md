These are the concepts and relations that need to be accounted for in our annotation.

# OWL Classes (Concepts)

1. Graphic Form (image canvas)
  - An image canvas for the whole text
  - An image subcanvas (glyph)
    - that has upper left corner coordinates (X, Y)
    - that has a size (Width, Height)
2. Graphological Form (character sequences)
  - A character sequence for the whole text
  - A character subsequence (segment)
    - that has an offset and a length (Offset, Length)
  - Two characters may be associated with one single glyph: e.g. "f" + "i" in Word
3. Lexicogrammatical Form (units)
  - A unit can be a syntactic, dependency, or rank structure (see below)
  - Each unit is always associated with a segment.
  - In rank structures, there is no unit that is not associated with a segment (view from below: graphology)
  - In rank structures, there is no unit that is not associated with a function (view from above: semantics)
4. Semantic Form (functions)
  - A semantic form is typically a composite structure.
  - In GUM-3, it is a composite structure.
  - In some approaches to semantics, it may also be represented as an atomic feature structure.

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