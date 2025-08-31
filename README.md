# 📌 ESLint + Prettier Universal Setup (Google Style)

This setup works for **all types of JavaScript/TypeScript projects**:  
✅ Vanilla JavaScript  
✅ React  
✅ TypeScript  
✅ Node.js / Express

It follows **Google’s JavaScript Style Guide** with **Prettier** for formatting.  
Every section is commented — just **uncomment what you need** depending on the project.

---

## 🚀 Installation

```bash
pnpm add -D eslint prettier eslint-config-prettier eslint-plugin-prettier eslint-config-google   eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y   @typescript-eslint/parser @typescript-eslint/eslint-plugin   eslint-plugin-node
```

---

## ⚙️ Configuration

### 1. `.eslintrc.json`

```jsonc
{
  "env": {
    "browser": true, // ✅ For frontend/React/Vanilla JS
    "node": true, // ✅ For backend/Node.js/Express
    "es2021": true, // ✅ Modern JS features
  },

  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module",
  },

  "extends": [
    "google", // ✅ Google Style Guide
    "plugin:prettier/recommended", // ✅ Prettier integration
  ],

  "plugins": [
    // "react",             // 👈 Uncomment if using React
    // "@typescript-eslint",// 👈 Uncomment if using TypeScript
    // "node"               // 👈 Uncomment if using Node.js/Express
  ],

  "rules": {
    "quotes": ["error", "double"], // ✅ Force double quotes
    "semi": ["error", "always"], // ✅ Force semicolons

    "prettier/prettier": [
      "error",
      {
        "semi": true,
        "singleQuote": false,
        "printWidth": 80,
        "tabWidth": 2,
        "trailingComma": "es5",
      },
    ],

    /* ========= React Rules ========= */
    // "react/react-in-jsx-scope": "off",
    // "react/prop-types": "off",
    // "react/jsx-uses-vars": "error",

    /* ========= TypeScript Rules ========= */
    // "@typescript-eslint/no-unused-vars": ["error"],
    // "@typescript-eslint/explicit-function-return-type": "off",

    /* ========= Node/Express Rules ========= */
    // "node/no-unsupported-features/es-syntax": "off",
    // "node/no-missing-import": "off"
  },

  "settings": {
    // "react": { "version": "detect" } // 👈 Uncomment for React
  },
}
```

---

### 2. `.prettierrc.json`

```json
{
  "semi": true,
  "singleQuote": false,
  "printWidth": 80,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

---

### 3. `.eslintignore`

```
node_modules
dist
build
```

---

### 4. `.prettierignore`

```
node_modules
dist
build
```

---

### 5. `.gitignore`

```
# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*

# Dependency directories
node_modules/
jspm_packages/

# Build outputs
dist/
build/
.cache/
.next/
out/

# TypeScript cache
*.tsbuildinfo

# Runtime data
pids
*.pid
*.seed
*.pid.lock

# IDEs & Editors
.vscode/
.idea/
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?

# Environment variables
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Coverage & testing
coverage/
*.lcov

# OS files
.DS_Store
Thumbs.db

# Optional: Lock files (if you don’t want them in repo)
# package-lock.json
# yarn.lock
# pnpm-lock.yaml

```

---

### 6. `package.json` Scripts

```jsonc
"scripts": {
  "lint": "eslint .",          // Run ESLint check
  "lint:fix": "eslint . --fix",// Auto-fix ESLint issues
  "format": "prettier --write ." // Format with Prettier
}
```

---

## 🔧 Usage

- **Check linting**

```bash
pnpm lint
```

- **Fix linting automatically**

```bash
pnpm lint:fix
```

- **Format code with Prettier**

```bash
pnpm format
```

---

## 📌 Which parts to use?

- **Vanilla JS project** → Keep only `google` + `prettier`
- **React project** → Uncomment React plugins & rules
- **TypeScript project** → Uncomment TypeScript parser & rules
- **Node/Express project** → Uncomment Node plugin & rules

---

✅ Now you have a **single ESLint + Prettier setup** you can use in any project.
