See the [explainer](Geometry-of-the-game-–-Explainer) page for a description of the problems, which our _coordinate systems_ aim to solve. Essentially:

* [Game World · H3](#game-world--h3)
  * Locate individual components of the ‹Game World›: game boards and areas/arenas/zones (groups of contiguous game boards)
  * Find neighbors of a ‹Game Board› in the ‹Game World›
  * Serialization of individual H3 and hexagrid coordinates
  * Serialization of the state of the ‹Game World›
* [Game Boards · hexagrids](#game-boards--hexagrids)
  * Locate individual components of a ‹Game Board›: faces, edges and vertices
  * Find neighbors of a cell in a ‹Game Board› — [relationships between the _parts_ of a cell and the _other parts_ in their vicinity](http://www-cs-students.stanford.edu/~amitp/game-programming/grids/#relationships)
  * Find shortest path between two cells in a ‹Game Board›
  * Serialization of the state of a ‹Game Board›
* [Hyperspace · graphs](#hyperspace--graphs)
  * Serialization of the _links_ between two cells of the same ‹Game Board›
  * Serialization of the _links_ between two cells of _different_ ‹Game Boards›
  * Find shortest path between two cells of _different_ ‹Game Boards›

# Game World · H3

`TODO`

Characteristics of the H3 geodesic coordinate system:

* Spherical; continuous
* Subdivision in hexagons, and a few pentagons, located in the seas
* Various zoom levels
* Resolution of 0.5m2
* Link to the physical world and lat/long coordinate system

# Game Boards · hexagrids

`TODO`

Characteristics of hexagrids

Components of hexagrids:

* Faces
* Edges
* Vertices

Grid cells in vicinity

# Hyperspace · graphs

`TODO`

# See also

* [#17](https://github.com/olange/arcade/issues/17) Coordinate systems for ‹game world› and ‹game boards›