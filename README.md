# 🧪 COMSOL Simulation Lab

> [!NOTE]
> Explore transient heat conduction on a rod with adjustable diffusivity, boundary temperatures and simulation time. A professional teaching companion to commercial multiphysics tools.

## 🚀 Live application

**https://comsol-simulation-lab.vercel.app**

## ✨ Features

| 🌡 | Heat equation — Explicit 1D finite-difference scheme. |
| 🎚 | Live parameters — Diffusivity, steps and boundary values. |
| 📈 | Field visualisation — Temperature profile on canvas. |
| 📐 | Stability note — Explicit scheme stability condition shown. |
| 📚 | Teaching focus — Clear labels, honest scope. |

## 🧱 Tech stack

- Professional single-page web application (HTML, CSS, vanilla JavaScript)
- All processing is client-side; saved data stays in your browser's local storage

## ▶️ Run locally

```powershell
cd C:\Users\malik\comsol-simulation
python -m http.server 8000
# open http://localhost:8000
```

The solver is a standard explicit finite-difference update documented in `app.js`.

---

Built by [MALIK1525](https://github.com/MALIK1525).
