# 📌 ESLint + Prettier Dependencies by Project Type

Use this guide to select the **correct dependencies** for your project type.  
You don’t need to install everything — just pick what’s relevant.  

---

## 1️⃣ Vanilla JavaScript (Browser or simple Node scripts)
```bash
pnpm add -D eslint prettier eslint-config-prettier eslint-plugin-prettier eslint-config-google
```
✔ Minimal setup with Google style + Prettier.  

---

## 2️⃣ React (JavaScript)
```bash
pnpm add -D eslint prettier eslint-config-prettier eslint-plugin-prettier eslint-config-google   eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y
```
✔ Includes React rules + accessibility rules.  

---

## 3️⃣ TypeScript (Vanilla or with React/Node)
```bash
pnpm add -D eslint prettier eslint-config-prettier eslint-plugin-prettier eslint-config-google   @typescript-eslint/parser @typescript-eslint/eslint-plugin
```
✔ Adds TypeScript parser & rules.  
👉 If **React + TS** → add React plugins too.  

---

## 4️⃣ Node.js / Express
```bash
pnpm add -D eslint prettier eslint-config-prettier eslint-plugin-prettier eslint-config-google   eslint-plugin-node
```
✔ Includes Node.js best practices.  

---

# 📌 Summary Table

| Project Type       | Required Dependencies |
|--------------------|------------------------|
| **Vanilla JS**     | `eslint prettier eslint-config-prettier eslint-plugin-prettier eslint-config-google` |
| **React (JS)**     | Vanilla + `eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y` |
| **TypeScript**     | Vanilla + `@typescript-eslint/parser @typescript-eslint/eslint-plugin` |
| **React + TS**     | React (JS) + TypeScript deps |
| **Node.js/Express**| Vanilla + `eslint-plugin-node` |

---

✅ Rule of thumb:  
- Start with **Vanilla setup** → always required.  
- Add **React/TS/Node** plugins only if your project needs them.  
