<div align="center">
  <img src="src-tauri/icons/128x128.png" width="96" alt="Inkpad logo">
  <h1>Inkpad</h1>
  <p><strong>Suas notas em Markdown, como arquivos de verdade.</strong><br>
  Um editor leve para Windows, feito com Tauri v2 e Rust — sem banco de dados, sem conta, sem nuvem.</p>

  <p>
    <a href="https://github.com/yanmathzz/inkpad/releases/latest"><img src="https://img.shields.io/github/v/release/yanmathzz/inkpad?style=flat-square&label=download&color=7C3AED" alt="Download"></a>
    <a href="https://github.com/yanmathzz/inkpad/stargazers"><img src="https://img.shields.io/github/stars/yanmathzz/inkpad?style=flat-square&color=F5C518" alt="Stars"></a>
    <img src="https://img.shields.io/badge/Tauri-v2-24C8D8?style=flat-square&logo=tauri&logoColor=white" alt="Tauri v2">
    <img src="https://img.shields.io/badge/Rust-stable-CE412B?style=flat-square&logo=rust&logoColor=white" alt="Rust">
    <img src="https://img.shields.io/badge/Windows-10%2F11-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11">
    <a href="LICENSE"><img src="https://img.shields.io/badge/licença-MIT-22C55E?style=flat-square" alt="Licença MIT"></a>
  </p>

  <p>
    <a href="#-download">Download</a> ·
    <a href="#-funcionalidades">Funcionalidades</a> ·
    <a href="#%EF%B8%8F-atalhos">Atalhos</a> ·
    <a href="#-compilar-do-código-fonte">Compilar</a> ·
    <a href="#-roadmap">Roadmap</a>
  </p>

  <img width="1275" alt="Inkpad — editor com sidebar de notas e preview Markdown" src="https://github.com/user-attachments/assets/38931ff6-108d-4ec1-a2bc-090d0a74412d" />
</div>

---

## ✨ Por que o Inkpad?

A maioria dos apps de notas guarda tudo num banco próprio ou na nuvem deles. O **Inkpad** faz o contrário: aponta para uma pasta do seu computador e trata cada arquivo `.md` como uma nota.

- 📂 **Suas notas são só arquivos** — abra no VS Code, Obsidian ou Bloco de Notas, versione com Git, sincronize com OneDrive/Dropbox.
- 🪶 **Leve de verdade** — instalador com **menos de 10 MB**, usando o WebView2 que já vem no Windows (um app Electron equivalente passa de 150 MB).
- 🔒 **100% offline** — sem conta, sem telemetria, nada sai da sua máquina.

---

## 📥 Download

Baixe o instalador (`.msi` ou `.exe`) na página de **[Releases](https://github.com/yanmathzz/inkpad/releases/latest)**, execute e pronto.

> Requer Windows 10 ou 11. O WebView2 já vem instalado nesses sistemas.

Na primeira execução, o Inkpad cria a pasta `~/Notas` — você pode trocar por qualquer outra nas configurações.

---

## 🚀 Funcionalidades

**Escrita**
- Editor Markdown com fonte monospace e **auto-save**
- **Toolbar de formatação**: negrito, itálico, tachado, títulos (H1–H3), código, bloco de código, citação, listas e separador
- **Modo foco** — esconde tudo e deixa só o texto (`Ctrl + Shift + F`)
- Contador de **palavras, caracteres e linha atual**

**Organização**
- **Sidebar** com busca instantânea por nome
- Notas ordenadas pela última modificação
- **Renomear** editando o título direto no topo da nota
- **Troca de pasta** — use qualquer diretório como cofre de notas
- **Retoma a última nota aberta** ao reiniciar o app

**Visualização**
- **Preview** Markdown alternável com `Ctrl + P` — títulos, listas, citações, links, imagens, código e mais
- Tema escuro inspirado no Obsidian

---

## ⌨️ Atalhos

| Atalho | Ação |
|---|---|
| `Ctrl + N` | Nova nota |
| `Ctrl + S` | Salvar nota |
| `Ctrl + P` | Alternar Editor / Preview |
| `Ctrl + F` | Buscar notas |
| `Ctrl + B` | Negrito |
| `Ctrl + I` | Itálico |
| `Ctrl + Shift + F` | Modo foco |
| `Tab` | Inserir 2 espaços |
| `Esc` | Fechar janela / sair do modo foco |

---

## 🛠️ Compilar do código-fonte

**Pré-requisitos:** [Node.js](https://nodejs.org) 18+, [Rust](https://rustup.rs) stable e as [dependências do Tauri para Windows](https://v2.tauri.app/start/prerequisites/).

```bash
git clone https://github.com/yanmathzz/inkpad.git
cd inkpad
npm install

npm run dev     # modo desenvolvimento, com hot reload
npm run build   # gera os instaladores
```

Os instaladores ficam em `src-tauri/target/release/bundle/` (`msi/` e `nsis/`).

### Como funciona

```
┌──────────────────────────┐   invoke()   ┌───────────────────────────┐
│  UI  (HTML + CSS + JS)   │ ───────────▶ │  Backend Rust (Tauri v2)  │
│  editor, preview, busca  │ ◀─────────── │  list / read / write /    │
│  parser Markdown próprio │    JSON      │  create / rename / delete │
└──────────────────────────┘              └─────────────┬─────────────┘
                                                        ▼
                                              📂 sua pasta de .md
```

A interface é JavaScript puro, sem framework e sem dependências de runtime. Todo acesso a disco passa pelos comandos Rust em [`src-tauri/src/lib.rs`](src-tauri/src/lib.rs).

```
inkpad/
├── ui/
│   ├── index.html        # Estrutura da interface
│   └── src/
│       ├── app.js        # Lógica do app + parser Markdown
│       └── style.css     # Tema escuro
└── src-tauri/
    ├── src/
    │   ├── main.rs       # Ponto de entrada
    │   └── lib.rs        # Comandos de arquivo
    ├── Cargo.toml
    └── tauri.conf.json
```

---

## 🗺️ Roadmap

- [ ] Tema claro
- [ ] Busca no conteúdo das notas, não só no nome
- [ ] Subpastas na sidebar
- [ ] Tabelas e checklists (`- [ ]`) no preview
- [ ] Builds para macOS e Linux

Tem uma ideia? [Abra uma issue](https://github.com/yanmathzz/inkpad/issues/new).

---

## 🤝 Contribuindo

Contribuições são bem-vindas!

1. Faça um fork do projeto
2. Crie uma branch: `git checkout -b feat/minha-feature`
3. Faça commit seguindo [Conventional Commits](https://www.conventionalcommits.org/pt-br/): `git commit -m "feat: minha feature"`
4. Abra um Pull Request

---

## 📄 Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).

<div align="center">
  <br>
  Feito por <a href="https://github.com/yanmathzz">@yanmathzz</a><br>
  <sub>Se o Inkpad te ajudou, deixe uma ⭐ — isso ajuda o projeto a chegar em mais gente.</sub>
</div>
