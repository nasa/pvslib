# Orders

This formalization includes properties and definitions about orders, such as abstract orders, Lattices, fix points, etc.

## Highlights

### Major theorems

| Theorem | Location | PVS Name | Contributors |
| --- | --- | --- | --- |
|Schroeder-Bernstein Theorem |`orders@set_antinsymmetric`|`inj_inj_bij`| Jerry James |
|Termination of the multiset ordering (Dershowitz-Manna) |`orders@finite_bags_order`|`bag_gt_noetherian`| Mauricio Ayala-Rincón, Nikson Bernardes Fernandes Ferreira, Arthur Trindade, Brian Matheus Rodrigues Ribeiro, Magno Martins da Silva |

### Relations and multiset orderings

* `relations_closure.pvs` Reflexive, symmetric, transitive, reflexive-transitive,
  and equivalence closures of a relation (moved from the TRS library).
* `noetherian.pvs` Noetherian relations (`noetherian?(R) = well_founded?(converse(R))`)
  and noetherian induction (moved from the TRS library).
* `finite_bags_order.pvs` The multiset ordering `>>` on finite bags (`structures@finite_bags`)
  induced by a noetherian strict order, its one-step version, and its termination
  (`bag_gt_noetherian`, `bag_gt_well_founded`).
* `finite_bags_order_nat.pvs` The multiset ordering on finite bags of natural numbers:
  `RC(>>)` is a total order.


![dependency graph](./orders-zoomed.svg "Dependency Graph")

# Contributors
* Alfons Geser, HTWK Leipzig, Germany
* [Bruno Dutertre](http://www.csl.sri.com/users/bruno), SRI, USA
* Jerry James, Utah State University, USA
* [César Muñoz](http://shemesh.larc.nasa.gov/people/cam), NASA, USA
* [Mariano Moscato](https://www.nianet.org/directory/research-staff/mariano-moscato/), NIA & NASA, USA
* Anthony Narkawicz, NASA, USA
* [Marco A. Feliú](https://www.nianet.org/directory/research-staff/marco-feliu/), NIA & NASA, USA
* [Sam Owre](http://www.csl.sri.com/users/owre), SRI, USA
* [Mauricio Ayala-Rincón](http://www.mat.unb.br/~ayala), University of Brasilia, Brazil
* André Galdino, Federal University of Goiás, Brazil
* Nikson Bernardes Fernandes Ferreira, University of Brasilia, Brazil
* Arthur Trindade, Federal University of Goiás, Brazil <arthsilva500@gmail.com>
* Brian Matheus Rodrigues Ribeiro, Federal University of Goiás, Brazil
* Magno Martins da Silva, Federal University of Goiás, Brazil

## Maintainer
* [César Muñoz](http://shemesh.larc.nasa.gov/people/cam), NASA, USA

# Dependencies
![dependency graph](./orders.svg "Dependency Graph")
