Each polyhedra you create consists of two parts:

1. A base "Uniform" polyhedra. These range from the very simple such as a cube or tetrahedron; right up to something as awesome and complex as the [Great dirhombicosidodecahedron](https://en.wikipedia.org/wiki/Great_dirhombicosidodecahedron). A full list can be seen [here](https://en.wikipedia.org/wiki/List_of_uniform_polyhedra) and a detailed explanation  [here](https://en.wikipedia.org/wiki/Uniform_polyhedron)

2. One or more "Conway operators". These are simple modifications of each face or edge and are based on work by the legendary mathematician John Conway.

## Understanding Conway Operators

Wikipedia has a [technical description](https://en.wikipedia.org/wiki/Conway_polyhedron_notation) but I shall attempt to give a simpler explanation here.

Let's start with an example. The simplest operator to understand is probably "Kis" (they have great names...).

When we apply Kis to a polyhedron we simply add a new vertex in the center of every face which we then push outwards or inwards towards the center point of the whole polyhedron. So for a cube we end up changing each square face into 4 triangular faces - one for each edge. 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b7/Conway_kC.png/150px-Conway_kC.png)

Another simple operator is Ambo. In this case we add a new vertex in the middle of each existing edge:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/87/Conway_aC.png/150px-Conway_aC.png)

However - we don't keep the existing vertices so the final shape looks quite different:

![](https://camo.githubusercontent.com/e88efe13bfe9af84f55093f534209098c72d135f/68747470733a2f2f7261772e6769746875622e636f6d2f6d696b6f6c616c7973656e6b6f2f636f6e7761792d686172742f6d61737465722f696d616765732f615f2e706e67)

