# Problems we need to solve

1. [Game World](#game-world--h3)
  * Locate individual components of the ‹Game World›: game boards and areas/arenas/zones (groups of contiguous game boards)
  * Find neighbors of a ‹Game Board› in the ‹Game World›
  * Serialization of individual H3 and hexagrid coordinates
  * Serialization of the state of the ‹Game World›
2. [Game Boards](#game-boards--hexagrids)
  * Locate individual components of a ‹Game Board›: faces, edges and vertices
  * Find neighbors of a cell in a ‹Game Board›
  * Find shortest path between two cells in a ‹Game Board›
  * Serialization of the state of a ‹Game Board›
3. [Hyperspace](#hyperspace--graphs)
  * Serialization of the _links_ between two cells of the same ‹Game Board›
  * Serialization of the _links_ between two cells of _different_ ‹Game Boards›
  * Find shortest path between two cells of _different_ ‹Game Boards›

# See also

* [#17](https://github.com/olange/arcade/issues/17) Coordinate systems for ‹game world› and ‹game boards›