# Histórico de mudanças

Todas as mudanças relevantes deste projeto são registradas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o
versionamento segue [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [0.1.0] - 2026-10-18

### Adicionado
- Site institucional estático da Vareleira em português do Brasil (`index.html`, `empresa.html`, `seguros.html`, `labs.html`, `rag.html`, `coe.html` e `acervo.html`), com cenário de referência em agosto de 2026.
- Contexto estruturado em JSON (`dados/contexto-v0.1.0.json`) para uso em mentorias, cursos e laboratórios de inteligência artificial.
- Identidade visual vetorial original sem dependências externas (`assets/site.css`, `assets/brasilia.svg`, `assets/vareleira-simbolo.svg` e `assets/favicon.svg`).
- Cópia preservada e atribuída do artigo de referência em `artigos/coe-ia-playbook.html`.
- Pipeline de validação, geração de versões HTML dos documentos Markdown e publicação no GitHub Pages (`scripts/site.py`, `tests/test_site.py` e `.github/workflows/pages.yml`), com domínio customizado `vareleira.com`.
- Conjunto completo de governança e licenciamento por componente: `LICENSE` (MIT para código e CC BY 4.0 para conteúdo), `LICENSES/`, `CITATION.cff`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `CONTRIBUTORS.md`, `DISCLAIMER.md`, `NOTICE.md`, `SECURITY.md` e `SUPPORT.md`.
