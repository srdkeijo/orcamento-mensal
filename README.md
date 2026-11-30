[# Orçamento Mensal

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

Para começar novamente com os dados de demonstração, remova as chaves `orcamento-mensal-v1` e `orcamento-mensal-theme` do armazenamento local do site.

## Arquivos
- `index.html`: aplicação completa (HTML, CSS e JavaScript).
- `README.md`: documentação.
- `.github/workflows/pages.yml`: publicação automatizada via GitHub Actions.
](https://srdkeijo.github.io/orcamento-mensal/#share=%7B%22income%22%3A%5B%7B%22name%22%3A%22Sal%C3%A1rio%22%2C%22value%22%3A738%7D%5D%2C%22expenses%22%3A%5B%7B%22name%22%3A%22Transporte%22%2C%22value%22%3A0%7D%2C%7B%22name%22%3A%22Cr%C3%A9dito%20celular%22%2C%22value%22%3A20%7D%2C%7B%22name%22%3A%22Unimerda%22%2C%22value%22%3A178.5%7D%5D%2C%22installments%22%3A%5B%7B%22name%22%3A%22Celular%22%2C%22value%22%3A139.9%7D%5D%2C%22weeks%22%3A4%2C%22transport%22%3A%5B%7B%22time%22%3A%2207%3A00%22%2C%22days%22%3A%5B2%2C2%2C2%2C2%2C2%5D%7D%2C%7B%22time%22%3A%2214%3A00%22%2C%22days%22%3A%5B2%2C2%2C2%2C2%2C2%5D%7D%5D%2C%22investmentRate%22%3A56.5%2C%22main%22%3A%5B47.7%2C31.3%2C21%5D%2C%22wallet%22%3A%5B80%2C10%2C10%5D%2C%22walletNames%22%3A%5B%22Viagem%20Amsterd%C3%A3%22%2C%22Upgrade%20PC%22%2C%22Aposentadoria%22%5D%2C%22free%22%3A%5B85.5%2C4.5%2C10%5D%2C%22debtors%22%3A%5B%5D%7D)
