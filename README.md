# Siam Sarker — Portfolio

Personal portfolio website for **Siam Sarker**, a final-year CSE undergraduate focusing on software development, applied machine learning (PyTorch, multimodal AI, AI agents), and systems programming (Rust).

Live site: [siam4201.github.io](https://siam4201.github.io)

## Features

- **Zero-dependency static site**: Built with semantic HTML, CSS, and vanilla JavaScript—no build tools or frameworks required.
- **Light & Dark Theme**: Respects `prefers-color-scheme` by default and persists manual theme toggles in `localStorage`.
- **Quick Contact Actions**: Direct `mailto:` link and one-click clipboard copy for email.
- **Responsive Layout**: Clean single-column layout styled with `Inter` and `JetBrains Mono`.

## Sections

- **Selected Projects**: Multimodal Medical Foundational Model (Azure Container Apps), Dual Surface-Subsurface Adapter (`DSSA-LUCAS`), Road Pavement Crack Detection (U-Net + Albumentations), and Handwritten Digit Detection.
- **Open Source**: Contributions to **XCL** (Xbox → Windows Compatibility Layer), specifically the Direct3D 12 shader recompiler written in Rust.
- **Research & Publications**: 5th ICECTE 2026 paper presentation and ongoing university research collaborations at AIUB.
- **Skills & Education**: Technical skills, spoken languages, and academic background.

## Project Structure

```text
.
├── index.html   # Page structure and portfolio content
├── styles.css   # Design tokens, light/dark themes, and responsive styles
└── script.js    # Theme switcher and copy-email functionality
```

## Local Preview

Because the site is purely static, you can open `index.html` directly in your browser or serve the directory with any static file server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
