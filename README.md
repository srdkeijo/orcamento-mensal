# Orçamento Mensal

Aplicação web estática para organizar receitas, despesas, transporte, aplicações financeiras e valores a receber.

## Funcionalidades
- Visão geral com renda, despesas, saldo livre, investimento e comprometimento.
- Indicadores: verde (abaixo de 80% comprometido), amarelo (80% a 100%) e vermelho (acima de 100%).
- Receitas, despesas recorrentes e parceladas editáveis.
- Transporte por dia da semana e horário, com estimativa mensal configurável.
- Percentual mensal de investimento configurável por slider ou entrada manual (por exemplo, digite `8` para definir 8%).
- Sliders de distribuição dos investimentos com redistribuição proporcional das demais categorias para manter 100%.
- Carteiras personalizáveis: adicionar, renomear, remover e ajustar a porcentagem de cada objetivo.
- Alocação de saldo não utilizado pessoalmente entre carteiras, variável e reserva de emergência.
- Compartilhamento por link dos dados atuais e botão para apagar os dados locais e restaurar os exemplos.
- Tema claro e escuro, com preferência salva no navegador.
- Exportação de todas as abas em um único documento PDF pela opção **Exportar PDF**.
- Controle de devedores e valores pendentes.
- Armazenamento local no navegador (`localStorage`), sem servidor.

## Valores de demonstração
Novas instalações começam com dados fictícios e editáveis: renda mensal de R$ 5.000,00; moradia de R$ 1.500,00; alimentação de R$ 700,00; água e energia de R$ 250,00; internet e telefone de R$ 120,00; lazer de R$ 250,00; compra parcelada de R$ 180,00; transporte estimado em R$ 5,00 por trecho, duas vezes ao dia, de segunda a sexta; quatro semanas por mês. O percentual de investimento inicial é 10%. Esses números são apenas exemplos, não recomendações financeiras.

## Como usar
Acesse [https://srdkeijo.github.io/orcamento-mensal/](https://srdkeijo.github.io/orcamento-mensal/) em um navegador. Navegue pelas abas e edite os campos diretamente. Na aba **Aplicações**, ajuste o percentual total da renda destinado a investimentos pelo slider ou digitando o número desejado; a distribuição interna continua sendo ajustada pelos sliders abaixo. Os dados ficam salvos somente no navegador atual. O botão **Compartilhar** cria um link que transporta uma cópia dos dados atuais; ao abrir, a outra pessoa importa essa cópia para o armazenamento local do próprio navegador. Qualquer pessoa que receber o link poderá ver os valores compartilhados: não inclua informações sensíveis. O botão **Apagar dados** remove os dados locais e restaura os exemplos iniciais.

O botão **Exportar PDF** abre a janela de impressão do navegador com todas as abas preparadas no mesmo documento. Selecione **Salvar como PDF** como destino. Por segurança, navegadores não permitem que uma página force o download silencioso de um PDF por meio de `Ctrl + P`; o usuário precisa confirmar o destino e o salvamento.

Para começar novamente com os dados de demonstração, basta clicar no botão "Apagar dados"

## Arquivos
- `index.html`: estrutura HTML e carregamento do Bootstrap 6.0 alpha e dos recursos locais.
- `styles.css`: identidade visual, temas e ajustes responsivos sobre os componentes e utilitários do Bootstrap 6.0 alpha (carregado por CDN).
- `README.md`: documentação.
- `.github/workflows/pages.yml`: publicação automatizada via GitHub Actions.

## Estrutura do código
- `index.html`: estrutura semântica da interface e carregamento dos recursos.
- `styles.css`: camada visual própria, com variáveis de tema e regras específicas do orçamento; o layout responsivo, os formulários, botões e tabelas aproveitam o Bootstrap.
- `app.js`: estado, persistência local, cálculos, renderização e interações, organizado por seções comentadas.
- `.github/workflows/pages.yml`: publicação no GitHub Pages.

A aplicação continua estática e não exige etapa de build. O CSS do Bootstrap 6.0 alpha.2 é carregado por CDN, portanto a primeira carga da interface depende de conexão com a internet. Para manter a compatibilidade com dados já salvos, a chave `orcamento-mensal-v2` e o formato de compartilhamento foram preservados.
