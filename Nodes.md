## Nodes

### Scene

The Scene node generates a procedural random prompt as a string. The prompt follows the following structure:

| Component       | Description                                                   |
| --------------- | ------------------------------------------------------------- |
| **C**omposition | The layout of the scene, cameras, number of protagonists, etc |
| **A**ctions     | Activites done by the character/protagonist(s)                |
| **C**haracter   | Main character, focusing on body type and faces, etc          |
| **C**lothes     | Include casual clothes, uniforms, swimsuits, underwear, etc   |
| **E**nvironment | The setting, including background, weather, time of day, etc  |

You can define some aspects of the scene directly in the node. If you want to have more control over what's generated, you can override these components by passing a string as input. This work particularly well with the node components, which are explained just below.

### Components

Node components also generate a procedural random prompt as a string. It can be used to have better control over the generation of each concept. You can then pass it to the Scene node or even us it as standalone.

### Seed

Each node has its own seed. This way, you can alter the generation of each component independently without changing the whole scene. The scene seed is just there as a fallback if a component is not set in the optional input.