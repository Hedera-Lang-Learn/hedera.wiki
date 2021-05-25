


### Database Table Usage
| Object | Table | Usage |
| --- | --- | --- |
| lattices | formnode  |NOT USED |
| | __lemmanode__ <br/> id	          1 <br/> label          sum, esse, fuī <br/> canonical   true <br/> gloss          to be, exist |Look up table. A way to say what a particular resource calls something, e.g, Morpheus calls *sum sum1* |
| | latticenode | These are the nodes that show up in the interface. It contains canonical words-definition nodes & weak nodes that refer to API |
| | latticenode_children |connects all nodes in the lattice |
| lemmatization | formtolemma |Preloaded with wonky  words, Logeion, etc. These words take precedence over API/language module |

