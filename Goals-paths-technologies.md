`NOTE` needs an update, we departed from the _Apollo Server_ of our early experiments for persistence, for a server less approach, using Firebase Hosting, Firestore & Functions, as Firebase eases distributing updates to the arena in realtime — which is the only part requiring a centralized datastore. Once the player chooses a game board — that is, a part of the arena to play within — and started the game, we hope to rely on peer-to-peer «local consensus» for the state of the game boards.

**Goals**

Olivier has outlined two complementary goals:
- revive an old arcade game table, adding a flat screen table top, reuse existing joysticks, run software on one or more raspberry-pi boards
- develop software to run on computers and/or mobile devices, where many players can interact, and each player can bring in a piece of game action

**Paths**

- how do we get there from the current D-arcade prototype consisting of one Apollo server and one Apollo client, both running on the computer via localhost?
- should we create a few initial scenarios or user stories, work towards implementing them, revising scenarios and priorities as we go along

**Technologies** (from a newbie perspective):

- learn how to add Apollo Mutations and Subscriptions, implement on prototype
- look at [@apollo-elements/lit-apollo](https://www.npmjs.com/package/@apollo-elements/lit-apollo/v/0.0.5) 
- learn more about WebComponents/LitElements; implement some interactive graphics on the prototype, reaching into the backend
- find out how to evolve the schema, the Apollo server code and the Apollo client code in parallel
- how shall we do graphics on client side: most likely svg, via d3.js? canvas? some other system?
- what kind of database do we need on the backend?
- we are aiming at a p2p distributed system: what network topologies? what authentication system do we need?  