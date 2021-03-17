# Problems we need to solve

1. ‹World Space› `TODO` 2D & 3D topographies / physical world (lat/long) coordinates;
   * matching a ‹Game World›, partitioned in: areas/arenas/zones; and ‹Game Boards›;
   * ‹Game Boards›, subdivided in adjacent cells – having in turn faces, edges and vertices;
   * coordinate transformations from _points_ in ‹World Space› to _points/parts_ in ‹Game World›;
   * inverse transformations from _points/parts_ in ‹Game World/Board› to _points_ in ‹World Space›.
2. ‹Screen Space› `TODO` 2D topography / pixels coordinates
   * coordinate transformations from _points/parts_ in ‹Game World› to _points_ in ‹Screen Space›;
   * coordinate transformations from _points/parts_ in ‹Game Board› to _points_ in ‹Screen Space›;
   * inverse transformations from _points_ in ‹Screen Space› to _points/parts_ in ‹Game World/Board›.

---

3. [Game World](#game-world--h3)
   * Locate individual components of the ‹Game World›: game boards and areas/arenas/zones (groups of contiguous game boards)
   * Find neighbors of a ‹Game Board› in the ‹Game World›
   * Serialization of individual H3 and hexagrid coordinates
   * Serialization of the state of the ‹Game World›
   * Location of origin game board (just to start playing with things): `8f1f91ad1b84456` (see [comment in #17](https://github.com/olange/arcade/issues/17#issuecomment-801306511))
4. [Game Boards](#game-boards--hexagrids)
   * Locate individual components of a ‹Game Board›: faces, edges, vertices — and _points_!
   * Find neighbors of a cell in a ‹Game Board›
   * Find shortest path between two cells in a ‹Game Board›
   * Serialization of the state of a ‹Game Board›
5. [Hyperspace](#hyperspace--graphs)
   * Serialization of the _links_ between two cells of the same ‹Game Board›
   * Serialization of the _links_ between two cells of _different_ ‹Game Boards›
   * Find shortest path between two cells of _different_ ‹Game Boards›

# Grids come in all flavors

## Toroidal Square Grid

![Toroidal Square Grid](images/20210210-mhwombat-toroidal-square-grid.png) (Source: [mhwombat/grid › wiki › square tiles](https://github.com/mhwombat/grid/wiki/Square-tiles))

## Cylindric Triangular Grid

![Cylindrical Triangular Grid](images/20210210-mhwombat-cylindrical-triangular-grid.png) (Source: [mhwombat/grid › wiki › triangular tiles](https://github.com/mhwombat/grid/wiki/Triangular-tiles))

# See also

* [#17](https://github.com/olange/arcade/issues/17) Coordinate systems for ‹game world› and ‹game boards›