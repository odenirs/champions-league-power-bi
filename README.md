# UEFA Champions League | Dashboard em Power BI

Projeto de portfólio para explorar campeões e artilheiros da principal competição europeia de clubes. O relatório combina uma visão histórica da competição com um recorte das temporadas do século XXI.

## Prévia do dashboard

### Visão geral
![Visão geral do dashboard da Champions League](imagens/dashboard-visao-geral.png)

### Século XXI
![Títulos por país e clube no século XXI](imagens/dashboard-seculo-21.png)

### Artilheiros
![Artilheiros por temporada e ranking histórico](imagens/dashboard-artilheiros.png)

## Páginas do relatório

- **Visão geral:** clubes com mais títulos, campeões por temporada e destaques de artilharia.
- **Século XXI:** análise dos campeões no período selecionado.
- **Artilheiros:** maiores goleadores por temporada e uma seleção dos 20 maiores do ranking histórico.

## Como abrir

1. Baixe o repositório e abra [Dashboard Champions.pbix](dashboard/Dashboard%20Champions.pbix) no Power BI Desktop.
2. Caso uma atualização solicite arquivos de origem, use **Transformar dados > Configurações da fonte de dados** para apontar os caminhos para a pasta [dados](dados/). A estrutura e as tabelas podem exigir ajustes de caminho no Power Query.
3. Se os escudos não aparecerem, confira sua conexão com a internet e a disponibilidade das URLs usadas no relatório.

## Dados e critérios

- A lista de campeões do século XXI abrange as temporadas de 2000/01 a 2025/26. A contagem histórica de títulos inclui a antiga Copa dos Campeões Europeus.
- O gráfico histórico de artilheiros contém **20 jogadores**, não todos os goleadores da competição. A tabela foi preenchida manualmente, com referência indicada no gráfico em **09/12/2026**, e inclui eliminatórias.
- O recorte de artilheiros da Champions a partir de 1992 usa outro critério e não inclui eliminatórias. Por isso, os totais das páginas não são necessariamente iguais.
- As bases não são atualizadas automaticamente. Algumas tabelas foram preparadas manualmente e exigem revisão antes de uma nova publicação. A data indicada no gráfico não implica que todos os dados do relatório tenham sido atualizados nesse dia.
- A base histórica de partidas consultada tem lacunas conhecidas e não deve ser usada para conclusões sem validação adicional.

## Fontes

- [UEFA: vencedores da competição](https://www.uefa.com/uefachampionsleague/history/winners/).
- [UEFA: artilheiros históricos](https://www.uefa.com/uefachampionsleague/news/0257-0e910cf2494a-5185150de9d4-1000--champions-league-all-time-top-scorers-cristiano-ronaldo-lion/).
- [UEFA: ranking histórico de jogadores](https://www.uefa.com/uefachampionsleague/history/rankings/players/goals_scored/).
- [Histórico de finais da competição](https://en.wikipedia.org/wiki/List_of_European_Cup_and_UEFA_Champions_League_finals).
- [Base histórica de partidas da Champions](https://github.com/CharlieGnomo/champions_uefa_data), utilizada como referência preliminar até 2021/22.

Projeto independente, sem vínculo oficial com a UEFA. Nomes, escudos e elementos visuais pertencem aos respectivos titulares; a presença de imagens no relatório não concede licença para outros usos.
