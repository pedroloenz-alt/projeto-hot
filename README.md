# projeto-hot

Site estático pronto para deploy na **Vercel**.

## Estrutura de pastas

```text
projeto-hot/
├── index.html       # Página principal
├── images/          # Imagens e logotipos (.jpg, .webp, .svg)
├── js/
│   └── events.js    # Script de eventos / pixel
├── media/           # Vídeos referenciados no HTML (14.mp4, kamy02.mp4)
├── .gitignore
└── README.md
```

## Deploy na Vercel

1. Conecte o repositório `pedroloenz-alt/projeto-hot` na Vercel.
2. Mantenha o **Framework Preset** como `Other` (site estático) e o **Root Directory** na raiz (`./`).
3. Faça o deploy.

> **Observação:** O `index.html` referencia os vídeos `media/14.mp4` e `media/kamy02.mp4`, que ainda não foram enviados para o repositório. Adicione-os na pasta `media/` caso deseje que os vídeos sejam exibidos.
