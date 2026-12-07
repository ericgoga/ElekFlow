<img width="300" height="300" src="src/main/resources/ca/qc/bdeb/sim/elekflow/IMGs/LogoDark.png" alt="ElekFlow logo">

# ElekFlow

A desktop app for drawing and simulating electrical circuits, built in Java and JavaFX. ElekFlow was our final-year project in the Computer Science and Mathematics program at Cégep Bois-de-Boulogne (team of 2, February to May 2026).

This is a fork of [20Vingt-Cent100/ElekFlow](https://github.com/20Vingt-Cent100/ElekFlow), my teammate's repository, which holds the full commit history.

![Two circuits built in ElekFlow, with the component library on the left, a component tooltip, and the properties panel on the right](elekflow-circuits.png)

*Two circuits built in ElekFlow: the component library on the left, a tooltip describing a component, and the properties panel (top right) for editing a component's values.*

![ElekFlow start screen with recent projects](elekflow-start-screen.png)

*The start screen, with recent projects and buttons to create or import a project.*

## My part: the interface and component system

- **JSON-driven component library:** 28 components in 6 categories, defined in JSON, so new components need no Java changes.
- **Custom JavaFX controls:** draggable component buttons (drag and drop through custom events, hover animations, tooltips) and a properties panel that generates one validated numeric field per electrical property.
- **Visuals:** about 32 SVG circuit symbols with light and dark themes, and CSS styling for the start and project-creation windows.
- **Collaboration:** worked on a dedicated interface branch and merged it into main through Git, resolving conflicts along the way.

My teammate built the simulation engine, the wiring, the canvas and the save format.

## Tech

Java 21, JavaFX, Gradle, JSON (json-simple), SVG (fxsvgimage), EJML for the circuit math, Protocol Buffers for saving projects.

## Run it

Requires JDK 21.

```
./gradlew run
```
