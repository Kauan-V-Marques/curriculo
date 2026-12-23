# Currículo online

Meu currículo em página web, publicado no GitHub Pages:
**https://kauan-v-marques.github.io/curriculo/**

PDF direto: [Português](Curriculo-Kauan-Victor-Marques.pdf) · [English](Resume-Kauan-Victor-Marques.pdf)

- Português e inglês, com botão para trocar o idioma (ou direto pelo link com `?lang=en`)
- Layout responsivo, que funciona bem no celular
- Botão "Salvar PDF", que gera a versão para impressão em A4
- Tema claro e escuro, seguindo a configuração do sistema

Feito só com HTML, CSS e um pouco de JavaScript, sem framework.

Para ver localmente, basta abrir o `index.html` no navegador.

## PDFs automáticos

Sempre que `index.html` ou `style.css` mudam na `main`, o workflow [`pdf.yml`](.github/workflows/pdf.yml) abre a página no Chrome headless, imprime as duas versões (`?lang=pt` e `?lang=en`) e salva os PDFs no repositório. Assim o PDF nunca fica desatualizado em relação à página, e os links continuam clicáveis.

Para gerar localmente:

```bash
google-chrome --headless --no-pdf-header-footer --print-to-pdf=Resume.pdf "file://$PWD/index.html?lang=en"
```

## Validação

O workflow [`validate.yml`](.github/workflows/validate.yml) roda o [html-validate](https://html-validate.org/) no `index.html` e verifica os links da página e do README com o [lychee](https://github.com/lycheeverse/lychee) a cada push.

```bash
npx html-validate index.html
```

---

<details>
<summary>English</summary>

### Online resume

Bilingual (PT/EN) resume page hosted on GitHub Pages, built with plain HTML, CSS and a little JavaScript.

- Language toggle (also via `?lang=en`), responsive layout, light/dark theme from system settings
- Print stylesheet for A4 output
- CI validates the HTML (html-validate) and checks for broken links (lychee)
- A GitHub Actions workflow regenerates both PDFs with headless Chrome on every change, so the downloadable PDF always matches the page

</details>
