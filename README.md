# Valdomiro — Estudos, Ciência e Humanidades

Site acadêmico pessoal: https://vcassiano8.github.io

## Stack
- Jekyll
- al-folio v1.x (al_folio_core e plugins Ruby)
- GitHub Pages e GitHub Actions

## Desenvolvimento local
Requisitos: Ruby 3.3.5, Bundler 4.x, Python 3.13 e ImageMagick.

```powershell
bundle install
py -m pip install --upgrade nbconvert
bundle exec jekyll serve
```

Abra http://localhost:4000.

Para gerar a versão estática:

```powershell
$env:JEKYLL_ENV = "production"
bundle exec jekyll build
```

O resultado fica em _site/.

## Estrutura
- _pages/: páginas acadêmicas e de navegação.
- _posts/: artigos do blog.
- _data/studies.yml: índice temático das páginas de estudo.
- _bibliography/: referências BibTeX.
- biologia/, filosofia/, historia/, literatura/, metodologia/: estudos HTML originais preservados nos mesmos caminhos.
- acervo-legado/: cópia arquivística da antiga página inicial.

## Migração progressiva
A etapa 1 introduz Jekyll/al-folio e cria um catálogo para as 171 páginas estáticas já existentes. Os URLs dos estudos são preservados. A conversão individual de páginas HTML para Markdown será feita em etapas posteriores, após validação do build e das rotas.

O runtime al-folio é fornecido pelo projeto https://github.com/alshedivat/al-folio e pelas gems/plugins versionados.