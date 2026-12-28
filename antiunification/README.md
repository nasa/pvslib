# antiunification

Anti-unification is the problem of detecting commonalities between terms: given two
terms, compute a generalization of both, that is, a term and two substitutions that
map it to each of the given terms. Anti-unification algorithms are a core tool for
detecting regularities in expressions, with applications such as plagiarism and
clone detection, parallel compilers and the autocorrection of code. The seminal work
on anti-unification is due to John C. Reynolds and Gordon D. Plotkin [3, 4]; it was
recently surveyed by David Cerna and Temur Kutsia [2].

This library specifies a syntactic and a commutative (C) anti-unification functional
algorithm, and proves their soundness and completeness. In addition, it proves the
functional equivalence of the commutative algorithm and the syntactic algorithm for
C-free problems (conservativity). The termination of the C algorithm uses the
multiset ordering of `orders@finite_bags_order`.

A previous version of the syntactic development was part of the [TRS](../TRS/README.md)
library.

## Highlights

### Major theorems

| Theorem | Location | PVS Name | Contributors |
| --- | --- | --- | --- |
| Soundness of syntactic anti-unification | `antiunif` | `antiunify_is_sound` | Ayala-Rincón, de Lima, Dias Lima, Kutsia, Moscato |
| Soundness of syntactic anti-unification (via ancestors) | `antiunif_ancestor` | `antiunify_is_sound_anc` | Ayala-Rincón, de Lima, Dias Lima, Kutsia, Mercandeli Rodrigues, Moscato |
| Completeness of syntactic anti-unification | `antiunif_synt_completeness` | `antiunif_is_complete` | Ayala-Rincón, de Lima, Dias Lima, Kutsia, Mercandeli Rodrigues, Moscato |
| Soundness of anti-unification modulo C | `antiunif_C` | `C_antiunify_is_sound` | Ayala-Rincón, de Lima, Dias Lima, Kutsia, Mercandeli Rodrigues, Moscato |
| Completeness of anti-unification modulo C | `antiunif_C_completeness` | `C_antiunif_is_complete` | Ayala-Rincón, de Lima, Dias Lima, Kutsia, Mercandeli Rodrigues, Moscato |
| Conservativity of the C algorithm over the syntactic one on C-free problems | `antiunif_CversusSynt_conservativity` | `antiunifyC_syntactic_equivalence` | Ayala-Rincón, de Lima, Dias Lima, Kutsia, Mercandeli Rodrigues, Moscato |

![](antiunification-zoomed.svg)

# Contributors

* [Mauricio Ayala-Rincón](http://www.mat.unb.br/~ayala), University of Brasília and Federal University of Goiás, Brazil
* [Thaynara Arielly de Lima](https://thaynaradelima.github.io), Federal University of Goiás, Brazil
* Maria Júlia Dias Lima, University of Brasília, Brazil
* [Temur Kutsia](https://www3.risc.jku.at/people/tkutsia/), RISC, Johannes Kepler University Linz, Austria
* Marcos Mercandeli Rodrigues, University of Brasília, Brazil
* Mariano Moscato, AMA Inc. / NASA LaRC, USA
* [Gabriel Ferreira Silva](https://gabriel951.github.io/), University of Brasília, Brazil

## Maintainer

* [Mauricio Ayala-Rincón](http://www.mat.unb.br/~ayala), University of Brasília, Brazil
* Mariano Moscato, AMA Inc. / NASA LaRC, USA

# Dependencies

![](antiunification.svg)

# References

[1] Mauricio Ayala-Rincón, Thaynara Arielly de Lima, Maria Júlia Dias Lima,
Mariano M. Moscato, Temur Kutsia. **_Verification of an Anti-unification
Algorithm in PVS_**. NFM 2025, pages 54–71.
[doi:10.1007/978-3-031-93706-4_4](https://doi.org/10.1007/978-3-031-93706-4_4).

[2] David M. Cerna and Temur Kutsia. **_Anti-unification and generalization:
A survey_**. In Proceedings of the 32nd International Joint Conference on
Artificial Intelligence, IJCAI 2023, pages 6563–6573.
[doi:10.24963/ijcai.2023/736](https://doi.org/10.24963/ijcai.2023/736).

[3] John C. Reynolds. **_Transformational systems and the algebraic structure
of atomic formulas_**. Machine Intelligence, 5:135–151, 1970.

[4] Gordon D. Plotkin. **_A note on inductive generalization_**. Machine
Intelligence, 5:153–163, 1970.
