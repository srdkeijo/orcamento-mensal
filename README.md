# Orçamento Mensal

Aplicação web estática para controlar receitas, despesas, transporte, aplicações financeiras e valores a receber, baseada na estrutura e nos valores iniciais da planilha **Orçamento Mensal V2.1.xlsx**.

## Funcionalidades
- Visão geral com renda, despesas, saldo livre, investimento e comprometimento.
- Indicadores: verde (até 80% comprometido), amarelo (80% a 100%) e vermelho (acima de 100%).
- Receitas, despesas recorrentes e parceladas editáveis.
- Transporte por dia da semana e horário, com estimativa mensal configurável.
- Sliders de investimentos com redistribuição proporcional das demais categorias para manter 100%.
- Controle de devedores e valores pendentes.
- Armazenamento local no navegador (localStorage), sem servidor.

## Valores iniciais
Salário R$ 738,00; crédito celular R$ 20,00; Unimerda R$ 178,50; celular parcelado R$ 139,90; transporte R$ 2,00 por viagem nos horários 07:00 e 14:00, de segunda a sexta; quatro semanas por mês. O investimento mensal inicial é 7% da renda. Distribuição: 5% carteiras, 5% ações e 90% reserva de emergência. Carteiras: 80%, 10% e 10%. Saldo livre: 95% carteiras e 5% ações.

## Como usar
Abra `index.html` em um navegador ou acesse o GitHub Pages. Navegue pelas abas e edite os campos diretamente. Na aba Aplicações, ajuste os sliders; os outros percentuais são redistribuídos proporcionalmente. Os dados ficam no navegador atual. Para limpar os dados salvos, remova a chave `orcamento-mensal-v1` do armazenamento local do site.

## Publicar via GitHub Pages
1. Envie os arquivos do projeto para a raiz da branch `main`.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment → Source**, selecione **GitHub Actions**.
4. O workflow `.github/workflows/pages.yml` publicará o site automaticamente a cada push na branch `main`.
5. Após a primeira execução bem-sucedida, acesse `https://srdkeijo.github.io/orcamento-mensal/`.

## Arquivos
- `index.html`: aplicação completa (HTML, CSS e JavaScript).
- `README.md`: documentação.
- `.github/workflows/pages.yml`: publicação automatizada via GitHub Actions (alternativa).
