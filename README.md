# GA-033: Entrega de código do trabalho final (2026)

Entregue pelo GitHub o código necessário para reproduzir todos os resultados do artigo. Use um framework atual de elementos finitos. A disciplina recomenda Firedrake e aceita alternativas como FEniCS (segunda recomendação), NGSolve, MFEM, FreeFEM, scikit-fem e deal.II.

## O que colocar na sua pasta

Crie uma pasta na raiz do repositório com o seu nome de usuário do GitHub. Inclua todo o código usado para gerar os resultados, da preparação das entradas ao pós-processamento, e um `README.md` com os passos para reproduzi-los.

- **Requisitos e instalação.** Informe as dependências, as versões usadas e como instalá-las. Indique eventuais restrições de sistema operacional e a plataforma em que você testou o código.
- **Entradas.** Se a execução exigir dados ou malhas, indique como obtê-los ou gerá-los e onde colocá-los.
- **Execução e resultados.** Liste os comandos na ordem de execução e indique de qual pasta executá-los. Diga quais arquivos ou valores esperar e associe cada saída à figura, tabela ou resultado correspondente no artigo.

Antes de enviar, teste as instruções em um clone novo, a partir de um ambiente limpo. Confira se a execução reproduz todos os resultados do artigo.

## Ambiente reproduzível com Pixi (opcional)

Se usar Pixi, crie o manifesto `pixi.toml` na pasta do seu trabalho com `pixi init --format pixi` e adicione as dependências com `pixi add`. Inclua no Git o manifesto e o `pixi.lock`, que registra as versões resolvidas. [Instalação do Pixi](https://pixi.prefix.dev/latest/installation/) · [Primeiros passos com Pixi](https://pixi.prefix.dev/latest/first_workspace/)

No seu `README.md`, indique `pixi install --locked` para recriar o ambiente em uma plataforma compatível, com as versões do `pixi.lock`. Se você definir uma tarefa chamada `reproduzir` no manifesto, documente `pixi run --locked reproduzir` para executá-la a partir da pasta do trabalho. Algumas referências para consulta: 

- [Referência de `pixi install`](https://pixi.prefix.dev/latest/reference/cli/pixi/install/)
- [Referência de `pixi run`](https://pixi.prefix.dev/latest/reference/cli/pixi/run/)

## Como enviar pelo GitHub

1. No GitHub, use o botão **Fork** para criar uma cópia do repositório da disciplina na sua conta. [Repositório da disciplina](https://github.com/lncc-ga033/trabalhos-finais-2026)
2. Substitua `USUARIO` pelo seu nome de usuário do GitHub nos comandos abaixo. Clone o seu fork, crie a branch de entrega e crie a sua pasta.

   ```sh
   git clone https://github.com/USUARIO/trabalhos-finais-2026.git
   cd trabalhos-finais-2026
   git switch -c add-trabalho-final-USUARIO
   mkdir USUARIO
   ```

3. Coloque os arquivos da entrega na sua pasta. Na raiz do repositório, faça o commit e envie a branch para o seu fork.

   ```sh
   git add -- USUARIO/
   git commit -m "Adiciona o código do trabalho final"
   git push -u origin add-trabalho-final-USUARIO
   ```

4. No GitHub, abra um pull request da branch `add-trabalho-final-USUARIO` do seu fork para a branch `main` de `lncc-ga033/trabalhos-finais-2026`. [Como abrir um pull request a partir de um fork](https://docs.github.com/pt/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork)
5. A revisão do pull request faz parte da avaliação. Após a aprovação, você poderá solicitar o merge.

## Avaliação do código

O código vale 2 dos 10 pontos do trabalho final. A nota dessa parte considera organização (peso 4) e reprodutibilidade (peso 6). Resultados do artigo que não puderem ser reproduzidos reduzem essa nota. Se o código não puder ser executado, a nota dessa parte será zero.
