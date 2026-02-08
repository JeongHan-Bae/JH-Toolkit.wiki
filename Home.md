<div align="center">
  <img
    src="https://raw.githubusercontent.com/bulgogi-framework/.github/main/res/img/Oree_smooth.svg"
    alt="Oree mascot"
    width="96">
  <h1 style="margin-top: 0.5em;">JH Toolkit — Wiki</h1>
  <p>API navigation model, documentation authority, and reading guidance.</p>
</div>

<hr>

## 🧭 What This Wiki Is

This Wiki is **not an API reference**  
and **not a mirror of implementation details**.

Its role is to explain:

- how the **public API surface of JH Toolkit is organized**
- how users are expected to **navigate and read the documentation**
- where **semantic authority lives**
- what information belongs **here**, and what explicitly does **not**

If you are looking for exact behavior, constraints, or guarantees,
this Wiki intentionally does **not** restate them.

Those are defined elsewhere.

---

## 📜 Documentation Is the System

JH Toolkit follows a strict documentation rule:

> **Doxygen defines the system.**

All of the following live **exclusively** in Doxygen documentation:

- semantic guarantees
- behavioral contracts
- valid and invalid usage
- constraints, assumptions, and corner cases

Anything not stated in Doxygen is **not part of the contract**.

This Wiki exists to help you **approach the Doxygen documentation correctly**,
not to reinterpret or duplicate it.

---

## 🧭 User-Facing API Entry Structure

JH Toolkit does **not** expose its public surface through a traditional
module hierarchy or dependency graph.

Instead, it is organized around a **set of user-facing API entry points**,
each represented by a **suffix-free forwarding header**
(for example, `<jh/async>`).

These entry points define **how users are expected to approach the toolkit**.

They are the *conceptual and navigational surface* of the library.

---

### Ordering and Meaning

The list of API entry points is ordered **alphabetically by forwarding header name**.

This ordering is chosen **purely for readability and navigation convenience** and:

- does **not** reflect internal structure
- does **not** imply module hierarchy
- does **not** encode dependency relationships

No semantic meaning should ever be inferred from the order.

---

### What the Linked Pages Are (and Are Not)

Each API entry links to a corresponding Markdown document under the main
JH Toolkit repository:

👉 https://github.com/JeongHan-Bae/JH-Toolkit

These linked pages are:

- **usage-oriented**
- **conceptual**
- **quick-start–level**

They are intended to answer questions such as:

- *What is this API entry for?*
- *When should I consider using it?*
- *What kind of problems does it address?*

They are **not exhaustive semantic specifications**.

They deliberately avoid enumerating every rule, constraint, or corner case.

---

### Where Semantics Actually Live

For **complete and authoritative semantics**, including:

- precise class and function behavior
- initialization and lifetime requirements
- template constraints and substitution rules
- documented warnings, assumptions, and edge cases

you must consult the **Doxygen documentation**.

Doxygen is the **only authoritative source of truth**.

It can be read either:

- directly inside an IDE (with **classic CLion** as the reference environment), or
- via the official pre-rendered web pages:  
  👉 https://jeonghan-bae.github.io/JH-Toolkit/

---

### Forwarding Headers and Documentation Mapping

Suffix-free forwarding headers (such as `<jh/async>`) act as
**aggregate API entry points**.

They do **not** have a one-to-one file-matching documentation page.

Instead:

- each forwarding header is documented via an **explicit overview page**
- concrete APIs are documented separately and cross-linked
- readers are guided intentionally from **entry point → overview → details**

You should **never infer behavior or structure from file names alone**,
and you should avoid relying on undocumented assumptions or AI-generated guesses.

---

## 📑 Complete List of User-Facing API Entry Points

<table>
  <tbody>
    <tr>
      <td><code>&lt;jh/async&gt;</code></td>
      <td align="center">🌀</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/asynchronous/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/concepts&gt;</code></td>
      <td align="center">🧩</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/conceptual/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/concurrency&gt;</code></td>
      <td align="center">🎍</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/concurrent/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/flat_multimap&gt;</code></td>
      <td align="center">🧱</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/core/flat_multimap.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/generator&gt;</code></td>
      <td align="center">🌀</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/asynchronous/generator.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/immutable_str&gt;</code></td>
      <td align="center">🧱</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/core/immutable_str.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/ipc&gt;</code></td>
      <td align="center">🛰️</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/synchronous/ipc.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/jindallae&gt;</code></td>
      <td align="center">⚗️</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/metax/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/meta&gt;</code></td>
      <td align="center">⚗️</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/metax/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/ordered_map&gt;</code></td>
      <td align="center">🧱</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/core/ordered_map.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/pod&gt;</code></td>
      <td align="center">🧊</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/pods/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/pool&gt;</code></td>
      <td align="center">🎍</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/concurrent/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/ranges_ext&gt;</code></td>
      <td align="center">🌗</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/ranges/range_ext.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/runtime_arr&gt;</code></td>
      <td align="center">🧱</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/core/runtime_arr.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/serio&gt;</code></td>
      <td align="center">🍯</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/serialize_io/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/sync&gt;</code></td>
      <td align="center">⏱️</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/synchronous/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/typed&gt;</code></td>
      <td align="center">🧬</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/typing/overview.md">API References</a></td>
    </tr>
    <tr>
      <td><code>&lt;jh/views&gt;</code></td>
      <td align="center">🔭</td>
      <td><a href="https://github.com/JeongHan-Bae/JH-Toolkit/blob/main/docs/ranges/views/overview.md">API References</a></td>
    </tr>
  </tbody>
</table>

---

## 🧭 How to Read JH Toolkit (Correctly)

A recommended reading order is:

1. **README** — understand goals, scope, and intent
2. **This Wiki** — understand the API navigation model and documentation rules
3. **Doxygen** — learn actual semantics, guarantees, and constraints

If you bypass Doxygen and rely on intuition, file names, or implementation details,
you are reading the project incorrectly.

---

## 🧭 Roadmap

For version milestones and planned evolution,
see **[Project Roadmap](./Roadmap)**.

---

## 🍖 Organization

The **[Joseonjok Bulgogi](https://github.com/bulgogi-framework)** organization
serves as a companion space for JH Toolkit.

It hosts visual assets, experimental projects,
and future multilingual or localized documentation.

The **core JH Toolkit project itself remains solely under JeongHan-Bae’s ownership**.

---

## 📜 License & Author

Licensed under **Apache 2.0**.  
Developed by **JeongHan-Bae**  
📧 mastropseudo@gmail.com  
🔗 https://github.com/JeongHan-Bae
