# 🎄 Christmas Tree of Sentences

### A 3D Christmas tree written with "Merry Christmas" in 26 different languages. ✨

A creative, interactive 3D Christmas experience built using **Three.js** and WebGL. Instead of traditional tree branches, this project uses sentences of Christmas greetings in different languages to construct a beautiful animated Christmas tree.

Watch the tree write itself from the bottom up, illuminate with colorful glowing lights, and bring the Christmas atmosphere to life with falling snow and gifts.

## ✨ Features

- 🌍 **26 Languages:** Christmas greetings in 26 different languages form the tree's branches and twigs.
- ✍️ **Self-Writing Animation:** The Christmas tree is progressively drawn from the bottom to the top.
- 💡 **Glowing Christmas Lights:** 400 colorful lights appear and twinkle across the branches.
- ⭐ **Glowing Star:** A beautiful glowing star appears above the tree.
- 🎁 **Falling Gifts Animation:** Colorful Christmas presents appear beneath the tree.
- ❄️ **Snowfall:** 2,500 animated snow particles create a winter atmosphere.
- 🔄 **Automatic Rotation:** The 3D tree continuously rotates for a better viewing experience.
- 🖱️ **Interactive Camera:** Drag to rotate the view and scroll to zoom in or out.
- 🎄 **Replay Animation:** Click the "Write it again" button to restart the complete animation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | UI styling and layout |
| JavaScript (ES Modules) | Animation and application logic |
| Three.js | 3D rendering and scene creation |
| WebGL | Hardware-accelerated graphics |
| OrbitControls | Interactive camera controls |
| UnrealBloomPass | Glowing light and bloom effects |
| EffectComposer | Post-processing pipeline |
| GLSL Shaders | Animated text rendering and lighting effects |
| HTML Canvas API | Generating text textures and particle textures |

## 🌍 Christmas Greetings

The tree is created using Christmas greetings in 26 languages, including:

- English – Merry Christmas
- Spanish – Feliz Navidad
- French – Joyeux Noël
- German – Frohe Weihnachten
- Italian – Buon Natale
- Portuguese – Feliz Natal
- Dutch – Vrolijk kerstfeest
- Polish – Wesołych Świąt
- Russian – С Рождеством
- Greek – Καλά Χριστούγεννα
- Japanese – メリークリスマス
- Korean – 메리 크리스마스
- Chinese – 圣诞快乐
- Vietnamese – Giáng sinh vui vẻ
- Filipino – Maligayang Pasko

And many more!

## 🚀 Getting Started

### Prerequisites

You need:

- A modern web browser with WebGL support.
- An active internet connection to load Three.js modules from jsDelivr CDN.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/tarunchaudharydev/Christmas_tree.git
```

**2. Navigate to the project directory**

```bash
cd Christmas_tree
```

**3. Run the project**

Open the HTML file using VS Code with the Live Server extension.

Alternatively, use any local HTTP server to serve the HTML file.

> Note: Since the project uses JavaScript ES modules, run it through a local web server instead of directly opening the HTML file with `file://`.

## 🎮 How to Interact

| Action | Result |
|---|---|
| Drag the mouse | Rotate the camera around the tree |
| Scroll the mouse wheel | Zoom in and out |
| Automatic rotation | View the tree from different angles |
| Click "🎄 Write it again" | Restart the animation |

## ⚙️ Customization

You can experiment with the following settings directly in the JavaScript code:

```javascript
const TREE_HEIGHT = 4.3;
const TREE_RADIUS = 1.7;
const LEVELS = 20;
const BUILD_TIME = 6;
const LIGHTS_ON = BUILD_TIME + 0.5;
```

You can also customize:

- `WORDS` – Add or change Christmas greetings.
- `COLOURS` – Change the Christmas light colors.
- `NB` – Adjust the number of Christmas lights.
- `NS` – Adjust the number of falling snow particles.
- `BUILD_TIME` – Change how long the tree takes to form.

## 📂 Project Structure

```text
Christmas_tree/
│
├── index.html    # Complete 3D Christmas tree implementation
└── README.md     # Project documentation
```

## 🤝 Contributing

Contributions, ideas, and improvements are welcome!

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a Pull Request.

---

<div align="center">

### 🎄 Merry Christmas & Happy Coding! ✨

**Built with JavaScript, Three.js, and a little Christmas magic.**

⭐ If you enjoyed this project, consider giving it a star!

</div>