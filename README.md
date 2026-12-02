# Arquivo Amaldiçoado

Uma página temática de **Jujutsu Kaisen** transformada em aplicativo móvel progressivo (PWA), criada como uma surpresa interativa em HTML, CSS e JavaScript puro.

O projeto apresenta fichas de feiticeiros, expansões de domínio, navegação por abas e uma animação de energia amaldiçoada. Ao tocar no selo **封** três vezes, uma mensagem especial é revelada em um domínio animado.

## 📸 Preview

Quando a captura estiver disponível em `assets/image1.png`, ela aparecerá aqui:

![Preview do projeto](assets/image1.png)

## ✨ Destaques

- Interface mobile-first com navegação inferior
- Instalação como aplicativo PWA
- Funcionamento offline por Service Worker
- Reprodutor de música para `musica.mp3`
- Barra de progresso da trilha
- Fichas interativas com detalhes dos personagens
- Animações de partículas e Canvas
- Easter egg ativado por três toques no selo
- Vibração em dispositivos compatíveis
- Suporte a áreas seguras de notch
- Suporte a movimento reduzido
- Sem framework ou processo de build

## 🚀 Executar localmente

Execute por um servidor HTTP. Abrir o arquivo diretamente pode restringir recursos da PWA e do áudio:

```powershell
python -m http.server 5500
```

Acesse:

`http://localhost:5500`

## 🎵 Música de fundo

Adicione um arquivo chamado `musica.mp3` na raiz do projeto:

```text
JujutsuComPh/
├── index.html
├── musica.mp3
├── manifest.webmanifest
├── sw.js
└── assets/
    └── image1.png
```

O navegador inicia apenas pela interação do usuário, devido às regras de reprodução automática em dispositivos móveis.

## 🌐 Publicar na Vercel

1. Acesse o painel da Vercel e importe `matheusgvg/JujutsuComPh`.
2. Preserve o diretório raiz como diretório do projeto.
3. O framework pode ser definido como **Other**.
4. Não é necessário build ou comando de saída.
5. Publique o projeto.

O arquivo `vercel.json` configura cache, tipos de arquivo e cabeçalhos básicos de segurança.

## 🛠️ Tecnologias

- HTML5 semântico
- CSS3 responsivo
- JavaScript
- Canvas API
- Web Manifest
- Service Worker
- Google Fonts

## 🎨 Estrutura

- `index.html` — interface, estilos e comportamento
- `manifest.webmanifest` — metadados da PWA
- `sw.js` — cache e funcionamento offline
- `favicon.svg` — ícone do aplicativo
- `musica.mp3` — trilha adicionada pelo proprietário
- `assets/image1.png` — captura para o preview
- `vercel.json` — publicação e headers HTTP

## 📄 Licença

Licenciado pela [MIT License](LICENSE).

Copyright © 2026 Matheus Vieira.

Jujutsu Kaisen é propriedade de seus respectivos autores e detentores de direitos. Este é um projeto feito por fã e não possui vínculo oficial.

