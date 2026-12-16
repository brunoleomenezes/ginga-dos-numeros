# Site de divulgação · agingadosnumeros.github.io

Site estático (HTML, CSS e um pouco de JavaScript, sem etapa de build) de divulgação do livro
*A ginga dos números: inteligência artificial conta a conta*, de Bruno Menezes.
Segue a identidade visual do livro e deste repositório: azul-marinho `#1C2A44`, dourado `#C99A3E`,
creme `#F4EDE0`, Poppins nos títulos, Caladea no texto e as faixas onduladas do calçadão de Copacabana.

## Publicar em https://agingadosnumeros.github.io/

Um endereço `NOME.github.io` exige uma conta ou organização do GitHub chamada `agingadosnumeros`
e, dentro dela, um repositório chamado exatamente `agingadosnumeros.github.io`.

1. Crie a organização gratuita `agingadosnumeros` em https://github.com/organizations/new
   (ou uma conta de usuário com esse nome).
2. Crie nela o repositório público `agingadosnumeros.github.io`.
3. Copie para a raiz desse repositório todo o conteúdo desta pasta `site/`
   (`index.html`, `404.html`, `.nojekyll`, `css/`, `js/`, `img/`) e faça o push na branch `main`.
4. Em *Settings → Pages*, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.

Em um ou dois minutos o site estará no ar.

## Ver localmente

```bash
cd site && python3 -m http.server 8000
```

e abra http://localhost:8000.

## Arquivos

- `index.html`: página única (capa, o livro, método, capítulos, exercícios e código, prefácio, autor, download e como citar).
- `css/style.css`: estilos; as faixas onduladas são SVG embutido no CSS.
- `js/main.js`: menu no celular, animação ao rolar e botões de copiar referência.
- `img/`: capas extraídas do PDF, foto do autor e cartões dos capítulos (`assets/` do repositório).
