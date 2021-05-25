


### Database Table Usage
| Object | Table | Usage |
| --- | --- | --- |
| __lattices__ | __formnode__ |NOT USED |
| | __lemmanode__ <br/> id: 1 <br/> context: morpheus <br/> lemma: sum <br/> node_id: 1 |Look up table. A way to say what a particular resource calls something, e.g, Morpheus calls *sum sum1* |
| | __latticenode__ <br/> id: 1 <br/> label: sum, esse, fuī <br/> canonical: true <br/> gloss: to be, exist | These are the nodes that show up in the interface. It contains canonical words-definition nodes & weak nodes that refer to API |
| | __latticenode_children__ <br/> id: 100688 <br/> from_latticenode_id: 1402 <br/> to_latticenode_id: 213518 |connects all nodes in the lattice |
| __lemmatization__ | __formtolemma__ <br/> id: 19 <br/> context: morpheus <br/> lang: lat <br/> form: erat <br/> lemma: sum1 |Preloaded with wonky  words, Logeion, etc. These words take precedence over API/language module |

