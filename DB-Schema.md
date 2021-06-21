


### Database Table Usage
| Object | Table | Usage |
| --- | --- | --- |
| __lattices__ | __formnode__ |NOT USED |
| | __lemmanode__ |Look up table. A way to say what a particular resource calls something, e.g, Morpheus calls *sum sum1* |
| | __latticenode__ | These are the nodes that show up in the interface. It contains canonical words-definition nodes & weak nodes that refer to API |
| | __latticenode_children__ |connects all nodes in the lattice |
| __lemmatization__ | __formtolemma__ |Preloaded with wonky  words, Logeion, etc. These words take precedence over API/language module |


![image](https://user-images.githubusercontent.com/5712116/122825263-b1430000-d2af-11eb-88b1-131da2d8d1d1.png)
