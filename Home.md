<div align="center">
  <img
    src="https://raw.githubusercontent.com/bulgogi-framework/.github/main/res/img/Oree_smooth.svg"
    alt="Oree mascot"
    width="96">
  <h1 style="margin-top: 0.5em;">JH Toolkit — Home</h1>
  <p>Welcome to the <b>JH Toolkit Wiki</b>.</p>
</div>

<hr>


## 🧭 Overview

**JH Toolkit** is a modular C++20 toolkit
built around behavioral compatibility and predictable semantics.

Each repository defines a specific layer of responsibility —
covering behavioral abstraction, asynchronous semantics,
deterministic data layout, and development infrastructure.

All modules evolve independently under a unified design philosophy.

---

## 📚 Modules

* **Conceptual Module** — defines the behavioral foundation layer of the toolkit.
  It serves as the central domain for describing and recognizing behaviors.
  New behavioral categories are continuously unified here as part of the toolkit’s long-term evolution.

* **Asynchronous Module** — defines the asynchronous semantics layer.
  It provides the framework for concurrent and deferred behavior,
  aligning asynchronous control with the overall behavioral model of the toolkit.

* **POD Module** — defines the Plain-Old-Data layer.
  It establishes layout-stable and trivially copyable value types
  for deterministic binary representation and memory-safe operations.

* **Ranges Repository** — provides the range infrastructure layer.
  It maintains compatibility with the C++ ranges model
  and supports composition of behavioral sequences and view adaptors.

* **Views Module** — defines the adaptor layer built atop the ranges foundation.
  It extends range transformations under the same behavioral semantics
  applied across the toolkit.

* **Macros Repository** — defines the meta-infrastructure layer.
  It centralizes preprocessor configuration, platform detection,
  and dual-mode header structure for consistent cross-compiler behavior.

* **Utility Repository** — hosts auxiliary components and experimental tools.
  It functions as an incubator where independent utilities are staged
  before migration into specialized repositories.

---

## 🐍 Philosophy

> **If it behaves like a duck, it is a duck.**

Behavior defines inclusion.
Each module exists to formalize a category of behavior,
not to enforce a hierarchy of types.

---

## 🧭 Roadmap

See **[Project Roadmap](./Roadmap)** for version progress and milestones.

---

<div>
  <img
    src="https://raw.githubusercontent.com/bulgogi-framework/.github/main/res/img/Bulgogi.svg"
    alt="Joseonjok Bulgogi Logo"
    width="128"
    style="vertical-align: middle;">
  <h2>
    🍖 Joseonjok&nbsp;Bulgogi&nbsp;Organization
  </h2>
</div>

The **[Joseonjok Bulgogi](https://github.com/bulgogi-framework)** organization
serves as the official companion space for **JH Toolkit**.

It functions as:

- 🖼️ A centralized repository for all toolkit-related visual assets (SVG/PNG)  
- 🧪 A sandbox for experimental projects built using JH Toolkit  
- 🌐 A future hub for multilingual documentation and localized resources  

While the organization hosts collaborative and illustrative content,  
the **core JH Toolkit project remains solely under JeongHan-Bae’s ownership**.

---

## 📜 License & Author

Licensed under **[Apache 2.0](https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/LICENSE)**.  
Developed by **JeongHan-Bae**  
📧 [mastropseudo@gmail.com](mailto:mastropseudo@gmail.com)  
🔗 [GitHub Profile](https://github.com/JeongHan-Bae)
