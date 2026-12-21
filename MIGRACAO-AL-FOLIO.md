# Migração Jekyll + al-folio — Etapa 1

## Escopo
Introduzir o starter al-folio v1.x e o Jekyll em uma branch de migração, sem substituir o acervo existente.

## Preservação verificada
- 171 páginas HTML em cinco áreas.
- Os estudos permanecem nos endereços /biologia/, /filosofia/, /historia/, /literatura/ e /metodologia/.
- A antiga página inicial foi copiada para /acervo-legado/.
- O arquivo de verificação do Google foi preservado.

## Configuração
- Gemfile e Gemfile.lock baseados no starter oficial al-folio v1.x.
- _config.yml adaptado para https://vcassiano8.github.io, baseurl vazio e idioma pt-BR.
- Workflow executa build em main e em migration/**; somente main publica no Pages.

## Validação pendente
O build real ainda precisa ser executado em runner. A conta GitHub havia apresentado bloqueio administrativo de faturamento que impedia a inicialização dos jobs. Antes de mesclar, verificar:
1. Home, Estudos, Blog, Bibliografia, Projetos, Currículo e 404.
2. As 171 rotas HTML originais.
3. Links internos, CSS, imagens, fórmulas e metadados.
4. Ausência de alteração nas URLs canônicas dos estudos.

## Próximas etapas
1. Executar o build Jekyll e corrigir incompatibilidades.
2. Comparar as rotas antigas com o conteúdo gerado em _site.
3. Converter gradualmente estudos prioritários para Markdown e layouts al-folio, preservando URLs ou criando redirecionamentos.
4. Organizar uma bibliografia BibTeX somente com referências confirmadas.