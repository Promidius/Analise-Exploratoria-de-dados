# Notas de Língua Portuguesa em duas escolas

Trabalho de Análise Exploratória de Dados do Bacharelado em Estatística da UFAM. O relatório descreve as notas de 649 estudantes, compara escolas e examina perfis de idade, faltas e desempenho. Todas as análises são descritivas.

## Arquivos

- `index.html` contém o relatório para leitura no navegador e publicação no GitHub Pages.
- `index.qmd` contém o texto, os cálculos, as verificações e os gráficos em R.
- `student-por.csv` contém os dados originais, separados por ponto e vírgula. Preserve a ordem das linhas para reproduzir os identificadores da análise de distâncias.

## Reprodução

Instale [R](https://cran.r-project.org/) e [Quarto](https://quarto.org/docs/get-started/). Em uma sessão de R, instale os pacotes necessários uma vez.

```r
install.packages(c("knitr", "rmarkdown"), repos = "https://cloud.r-project.org")
```

Abra um terminal na pasta que contém o arquivo de dados e execute o comando abaixo. Também é possível abrir o arquivo Quarto no RStudio e selecionar **Render**.

```sh
quarto render index.qmd
```

Abra o novo `index.html`. A página inclui os códigos e as versões do R e dos pacotes. A renderização foi testada com Quarto 1.11.9 e R 4.6.2. Não há sorteios na análise.

## Dados e atribuição

Cortez, P. (2008). [Student Performance](https://doi.org/10.24432/C5TG7T). UCI Machine Learning Repository. Licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). O arquivo de Língua Portuguesa é redistribuído sem modificações.

## Publicação

Os arquivos ficam na raiz do repositório. Em **Settings → Pages**, selecione **Deploy from a branch**, a branch principal e a pasta **/(root)**. Após cada alteração do relatório, renderize novamente e atualize tanto o fonte quanto o HTML.
