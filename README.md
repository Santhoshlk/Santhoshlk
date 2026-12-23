<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,50:3b0a0a,100:8b0000&height=220&section=header&text=Santhosh%20Lukka&fontSize=58&fontColor=f5f5f5&fontAlignY=36&desc=Real-Time%20Rendering%20%C2%B7%20Engine%20Programming%20%C2%B7%20C%2B%2B&descAlignY=58&descSize=18&animation=fadeIn" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=E04444&center=true&vCenter=true&width=640&lines=I+write+renderers+in+C%2B%2B+and+OpenGL;Umbra+%3A%3A+3D+renderer;Tessera+%3A%3A+2D+game+engine;Currently+lighting+things+in+the+dark" alt="I write renderers in C++ and OpenGL"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C++-0d0d0d?style=for-the-badge&logo=cplusplus&logoColor=E04444"/>
  <img src="https://img.shields.io/badge/OpenGL_4.6-0d0d0d?style=for-the-badge&logo=opengl&logoColor=E04444"/>
  <img src="https://img.shields.io/badge/GLSL-8B0000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/SDL3-8B0000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Unreal_Engine_5-0d0d0d?style=for-the-badge&logo=unrealengine&logoColor=E04444"/>
</p>

---

## 🔦 Umbra · OpenGL renderer

<a href="https://github.com/Santhoshlk/Shaders"><img src="https://img.shields.io/badge/View_repo-8B0000?style=flat-square&logo=github&logoColor=white"/></a>
<img src="https://img.shields.io/github/v/release/Santhoshlk/Shaders?style=flat-square&color=8b0000&label=latest%20release"/>
<img src="https://img.shields.io/badge/status-active-e9a21f?style=flat-square"/>

A 3D renderer in C++ and OpenGL 4.6, built on my own abstraction layer.

- **Lighting:** Phong shading with directional, point and spot lights, distance attenuation, up to 5 point lights and 8 spotlights per scene
- **Spotlights:** soft-edged cones, plus a flashlight that follows the camera
- **Core:** buffer, vertex array and shader abstractions, single-file shader parsing, uniform location caching, direct state access, batch rendering, ImGui tooling

<!-- SCREENSHOTS: add the three images to an "assets" folder in this repo, then delete this line and the closing one below

<p align="center">
  <img src="assets/flashlight.png" width="98%"/>
  <img src="assets/spotlight-hard.png" width="48%"/>
  <img src="assets/spotlight-soft.png" width="48%"/>
</p>
<p align="center"><sub>Flashlight · hard cutoff · soft edge</sub></p>

-->

The one line between a hard-edged disc and a real spotlight:

```glsl
// cosines: 1.0 at the centre of the cone, cutoff at the edge  ->  remapped to 1..0
float fadeoff = (currentvalue - light.cutoff) / (1 - light.cutoff);
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#3b0a0a','primaryTextColor':'#f5f5f5','primaryBorderColor':'#e04444','lineColor':'#e04444'}}}%%
classDiagram
  LightBase <|-- DirectionalLight
  LightBase <|-- PointLight
  PointLight <|-- SpotLight
  LightBase : color
  LightBase : ambient, diffuse
  LightBase : UseLight()
  DirectionalLight : direction
  PointLight : position
  PointLight : attenuation
  SpotLight : direction
  SpotLight : cutoff
```

---

## 🧩 Tessera · 2D game engine

<a href="https://github.com/Santhoshlk/Game-Engines"><img src="https://img.shields.io/badge/View_repo-8B0000?style=flat-square&logo=github&logoColor=white"/></a>
<img src="https://img.shields.io/badge/status-active-e9a21f?style=flat-square"/>

A 2D engine in C++ with SDL3 as the platform layer and my own OpenGL renderer doing the drawing.

- **Renderer:** API-specific backends behind one swappable interface
- **ECS:** entities as IDs, components as plain data, signature-matched systems *(in progress)*
- **Runtime:** frame cap, delta time, colour-coded console and file logger

---

## ⚔️ CombatLearning · Unreal Engine 5

<a href="https://github.com/Santhoshlk/CombatLearning"><img src="https://img.shields.io/badge/View_repo-8B0000?style=flat-square&logo=github&logoColor=white"/></a>
<img src="https://img.shields.io/badge/status-complete-2ea44f?style=flat-square"/>

An action-RPG combat framework in C++ on the Gameplay Ability System, with three boss fights.

<details>
<summary><b>What's inside</b></summary>
<br>

| | |
|:--|:--|
| **Combat** | GAS damage pipeline with curve-table scaling, directional hit-reacts, block / counter / parry, posture, rage, lock-on, motion-warped attacks |
| **Bosses** | Frost Giant, Glacier Mage and Guardian, with phase transitions and async enemy spawning |
| **AI** | Native C++ `BTTask` / `BTService` / `BTDecorator`, EQS |
| **Traversal** | Custom climbing mode on `UCharacterMovementComponent`, directional hop, Control Rig hand and foot IK |
| **Architecture** | Event-driven UI with no polling, data-driven inventory and equipment plugin |

</details>

---

## 📦 More

| Repo | What it is |
|:--|:--|
| [**CppAdvancedLearning**](https://github.com/Santhoshlk/CppAdvancedLearning) | C++20 concurrency and memory: threads, locks, condition variables, futures, atomics, parallel execution policies, RAII, smart pointers |
| [**kingC**](https://github.com/Santhoshlk/kingC) | C fundamentals: pointers, strings, structs, preprocessor |

## 🛠️ Tech

| | |
|:--|:--|
| **Graphics** | OpenGL 4.6 · GLSL · GLFW · GLEW · GLM · SDL3 · ImGui |
| **C++** | Concurrency · move semantics · RAII · templates |
| **Unreal** | GAS · CMC · Control Rig · Motion Warping · Behavior Trees · EQS · Niagara |
| **Tools** | Visual Studio · CLion · Rider · Git |

## 📈 Activity

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Santhoshlk&bg_color=0d0d0d&color=f5f5f5&line=8b0000&point=ff4d4d&area=true&area_color=8b0000&hide_border=true" width="98%"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=Santhoshlk&background=0D0D0D&ring=E04444&fire=E04444&currStreakLabel=E04444&currStreakNum=F5F5F5&sideNums=F5F5F5&sideLabels=F5F5F5&dates=9A9A9A&hide_border=true"/>
</p>

<p align="center">
  <a href="mailto:lukksanthosh@gmail.com"><img src="https://img.shields.io/badge/lukksanthosh@gmail.com-8B0000?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b0000,50:3b0a0a,100:0d0d0d&height=110&section=footer" width="100%"/>
</p>
