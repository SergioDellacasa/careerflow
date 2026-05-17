# Career Flow by NM dev

Plataforma de orientación vocacional con IA conversacional.

## Deploy en Vercel (gratis)

### 1. Subir a GitHub

1. Entrá a github.com → New repository
2. Nombre: `careerflow`
3. Público o privado (cualquiera)
4. Subí todos estos archivos

### 2. Conectar con Vercel

1. Entrá a vercel.com con tu cuenta de GitHub
2. "Add New Project" → elegí el repo `careerflow`
3. Framework: **Next.js** (lo detecta automático)
4. Antes de hacer Deploy, andá a **Environment Variables** y agregá:
   - Nombre: `ANTHROPIC_API_KEY`
   - Valor: tu API key (sk-ant-...)
5. Hacé clic en **Deploy**

En 2 minutos tenés una URL pública tipo `careerflow.vercel.app`

## Estructura

```
careerflow-web/
├── pages/
│   ├── index.jsx        # Página principal
│   ├── _app.jsx         # App wrapper
│   └── api/
│       └── chat.js      # Proxy seguro a Anthropic API
├── public/
│   ├── css/main.css     # Estilos
│   └── js/app.js        # Lógica del chat
├── package.json
├── next.config.js
└── .gitignore
```

## La API key es segura

La key de Anthropic **nunca se expone al navegador** — solo existe en el servidor de Vercel como variable de entorno.
