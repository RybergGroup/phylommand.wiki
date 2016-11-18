This project is still no public, but will be shortly.

# Welcome to the phylommand wiki!
Phylommand is a software package including four plus one programs. The four core programs are for creating, manipulating, and/or getting basic statistics from trees or working with pairwise alignments. The README file packed with the source code contain the information you need to compile the programs, and the EXAMPLE file contains some examples to get you started. There are files for the examples in the example_files folder. For help on each specific program use the --help or -h switch, e.g.:

    treebender -h

Complementary documentation is available through the links under the manual heading below.

## [Treebender](treebender)
Is the major program in phylommand to manipulate and get statistics from individual trees. You may get the branch length, get the sum of the branch lengths, set all branch lengths to a given value, multiply branch lengths in whole tree, a defined clade, or after a certain distance from the root, set short branches to zero, get depth of tree, distance to the root of all tips, get patristic distances, get the number of nodes with more than given support, get the log of the product of the support values (if support is probabilities = clade credibility), get statistics on internal node values (including values given in treeannotator/figtree format), clear internal nodes, get the numbers of the branches (used by some other functions), get the number of tips, get the tip names, change tip names, drop tips from the tree, test if a group is monophyletic, root on midpoint or using outgroup, get an outgroup that maximize the proportion of given tips in the outgroup compared to the tips that are not in the given set (or root on this group directly), ladderize tree, do nni branch swapping, generate random topologies, cluster tips based on tree,  split trees, get a subset of trees from a file, get matrix representation of a (set of) tree(s), and convert tree format between newick and nexus. 

## [Treeator](treeator)

## [Contree](contree)

## [Pairalign](pairalign)

## Rudisvg
Rudisvg is a rudimentary svg viewer that can be used to view trees output as svg by treebender (except for colors and different fonts). It is not meant to be a complete svg viewer but only a way to get a quick look at a tree.You should be able to move the tree around using the arrow keys, and zoom in and out with + and -.

<img src="https://github.com/mr-y/phylommand/wiki/rudisvg_tree.png" width="300" alt="Tree displayed by rudisvg">

## [Examples](examples)
[Examples](examples)

