# Projetos do Ecoar

Site de trabalho da Corregedoria Regional da Justiça Federal da 1ª Região: https://ecoar-coger.github.io/

- `index.html`: site inteiro, em um só arquivo. Cada `<section class="vista">` é uma página (Início, Projetos, Notícias, Como medimos, Observatório, Créditos), e cada projeto tem a sua (`projeto-...`).
- Notícias: só as publicadas no portal do TRF1, com link. Ao incluir uma, acrescente o item em Notícias, atualize as quatro da página inicial e, se for o caso, a página do projeto.
- Situação de um projeto: mude o botão em Projetos, a página do projeto, os botões em "Outros projetos do tema" e os totais do filtro.
- Painéis: Os que têm site próprio (Justiça Verde e Observatório Previdenciário do CJF) entram por link.
- `julgamento-efetivo/`: painel do Julgamento Efetivo. Para atualizar os números, edite `julgamento-efetivo/dados.json`.

Cada painel novo fica na sua própria pasta. Não publique número de processo, nome de parte nem dado pessoal.
