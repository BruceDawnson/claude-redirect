# Estelar — Dezembro 2026

Site estático responsivo para o planejamento de conteúdo de dezembro da Estelar Incorporadora. O ponto de entrada é `index.html`; as artes ficam em `img/`.

## Deploy no Vercel

O projeto não requer Node.js, dependências, comando de build nem `vercel.json`. Importe a raiz do repositório no Vercel e mantenha o preset **Other** (se solicitado), sem comando de build, servindo os arquivos estáticos a partir da raiz.

Para deploy pela CLI, na raiz do repositório:

```bash
vercel
```

Quando estiver pronto para produção:

```bash
vercel --prod
```

## Pré-visualização local

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000`. As fontes Inter e Montserrat são carregadas do Google Fonts; sem acesso externo, o navegador usa fontes alternativas locais.
