Each polyhedra you create consists of two parts:

1. A base "Uniform" polyhedra. These range from the very simple such as a cube or tetrahedron; right up to something as awesome and complex as the [Great dirhombicosidodecahedron](https://en.wikipedia.org/wiki/Great_dirhombicosidodecahedron). A full list can be seen [here](https://en.wikipedia.org/wiki/List_of_uniform_polyhedra) and a detailed explanation  [here](https://en.wikipedia.org/wiki/Uniform_polyhedron)

2. One or more "Conway operators". These are simple modifications of each face or edge and are based on work by the legendary mathematician John Conway.

## Understanding Conway Operators

Wikipedia has a [technical description](https://en.wikipedia.org/wiki/Conway_polyhedron_notation) but I shall attempt to give a simpler explanation here.

Let's start with an example. The simplest operator to understand is probably "Kis" (they have great names...).

When we apply Kis to a polyhedron we simply add a new vertex in the center of every face. So for a cube we end up changing each square face into 4 triangular faces - one for each edge. 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b7/Conway_kC.png/150px-Conway_kC.png)

The new vertices can be placed nearer or further from the object's center which results in different looking results from the same basic operation.

Another simple operator is Ambo. In this case we add a new vertex in the middle of each existing edge:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/87/Conway_aC.png/150px-Conway_aC.png)

However what this diagram doesn't show is that we don't keep the existing corner vertices. They collapse down to new faces so the final shape looks quite different:

![](https://camo.githubusercontent.com/e88efe13bfe9af84f55093f534209098c72d135f/68747470733a2f2f7261772e6769746875622e636f6d2f6d696b6f6c616c7973656e6b6f2f636f6e7761792d686172742f6d61737465722f696d616765732f615f2e706e67)

You can find detailed descriptions of all the operators on Wikipedia and other places but here are a few interesting points to note:

1. Some operators can be formed by combining other operators. For example "Expand" is the same as applying "Ambo twice in a row.
2. Applying "Dual" twice returns you to the original shape.
3. Some operators move vertices and some leave them in the same place and simply add new ones. If you can't see any difference try adding another operator afterwards to see what difference it makes. (see "Face scale" below which can help with visualising the results of an operator)
4. Some operators will fail in certain situations and do nothing. Dual is quite sensitive. Sometimes this is simply a bug which I hopefully fix over time.
5. Try combining operators and experiment with the order in which they happen. 

## "Pseudo" operators

I've also added a few items to the list that are useful but aren't Conway operators. For example "Face scale" separates each face from it's neighbours and shrinks or grows it relative to its center. 

## Face selection

Where it makes sense - you can choose to apply an operator to only a subset of faces. For example Kis can be applied selectively in this way. (Operators that effect edges have to work on all faces as a face's edges are shared with it's neighbours). You can select faces based on the number of sides and other criteria.

## The "Amount" slider

Depending on the operator this will control various things:

1. For operators such as "Kis" this controls how much the new vertex is pushed towards or away from the center of the polyhedron
2. For operators that add vertices this will sometimes effect the placement of the new vertices. (Usually only when the new vertices are already placed off center - either on the edge or on a face)