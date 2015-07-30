# Introduction
*GAM* stands for *G*eneralised *A*nnotation *M*odel. At the first moment, this model of annotation is conceived of as a medium for exchanging annotations among different software applications developed by different research teams in Systemic Functional Linguistics. Once our applications can export and import annotations in such a format, secondary goals would be to: 1) develop an SFL annotation bank in the lines of Penn Tree Bank and the Penn Derivation Bank, which accounts for register variation, 2) create software applications for the SFL research community that makes use of such annotations directly, and 3) enable scholars with a transformational background to understand how their work relates to ours: differences and similarities.

# Requirements
1. the model MUST be in OWL and specifically OWL-DL dialect
2. the model MUST be able to represent: 
    1. *syntactic structures*, 
    2. *constituency structures*, 
    3. *dependency structures*, 
    4. *rank structures* and 
    5. *derivational structures*.
3. the model MUST make use of suitable language for each representation 
    - it should be theory independent (i.e. independent of any linguistic description)
4. the model MUST be stratified (at least, graphological, lexicogrammatical, and semantic structures).
    - The model MUST allow for inter strata mappings/associations 
    - The implications of whether the model is stratified or it allows for inter strata associations shall be further explored 
5. the model MUST account for the following concepts:
    - order relations (in the sense of relations between siblings) which can be an absolute or relative specification. The relative specification provides a (partial) ordering between units while the absolute specification anchors the element in a place. Relative order relation is transitive (a<b<c == a<c)
    - parent child relations (in the sense of part-whole). This relation is transitive (Parts of parts are parts of the whole) and antisymmetric (Nothing is a part of its parts)
    - dependency relations  
