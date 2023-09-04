## Overview
A UCL 2021-22 foi a 67ª edição da maior competição de clubes europeus organizada pela UEFA, com 
um total de 80 equipes das 54 de 55 associações filiadas a UEFA participaram da edição 2021–22 da Liga dos Campeões. 

A final foi disputada no Stade de France, em Saint-Denis, França, no dia 28 de maio de 2022. Em uma reedição das finais de 1981 e 2018, o Real Madrid foi campeão pela 14ª vez em sua história ao bater o Liverpool, por 1-0. O gol decisivo foi marcado por Vinícius Junior aos 59 minutos da partida.

Mas será que o Real Madrid foi realmente o melhor time da competição? A ideia desse relatório é fazer uma análise explanatória com os dados obtidos de um dataset no Kaggle (UCL | Matches & Players Data), utilizando o ecossistema **Hadoop** e principalmente o **Hive**, afim de levantarmos ideais para mensurar os dados e chegar ao resultado do melhor time da competição.

## Fonte
UCL | Matches & Players Data - https://www.kaggle.com/datasets/azminetoushikwasi/ucl-202122-uefa-champions-league

## Esquema dos dados
### Arquivos
O dataset possui um conjunto de arquivos no formato **CSV**:
* attacking.csv
* attempts.csv
* defending.csv
* disciplinary.csv
* distributon.csv
* goalkeeping.csv
* goals.csv
* key_stats.csv

Cada arquivo desse apresenta diferentes estatísticas, que serão melhor exploradas em tópicos abaixo. 

### Infraestrutura 
GCP - Google Cloud

* Foi criado um cluster de Nó único (1 mestre, 0 worker) no GCP, afim de apresentarmos o uso do ecossistema Hadoop:

![image](https://github.com/duhtrintin/UCL_analysis_hive/assets/424026/ac1a8d17-e277-46d5-9311-fe9e6908bf1b)

* Os arquivos foram carregados e armazenados para dentro do sistema de arquivos do Hadoop (HDFS):
  * `hdfs dfs -put attacking.csv /user/duh_trintin/datasets`
  * `hdfs dfs -put attempts.csv /user/duh_trintin/datasets`
  * `hdfs dfs -put defending.csv /user/duh_trintin/datasets`
  * `hdfs dfs -put disciplinary.csv /user/duh_trintin/datasets`
  * `hdfs dfs -put distributon.csv /user/duh_trintin/datasets`
  * `hdfs dfs -put goalkeeping.csv /user/duh_trintin/datasets`
  * `hdfs dfs -put goals.csv /user/duh_trintin/datasets`
  * `hdfs dfs -put key_stats.csv /user/duh_trintin/datasets`

* Logo após, foi necessário realizar a criação das tabelas no Hive, tabelas essas gerenciadas, atreladas aos dados:

`CREATE DATABASE football_db;`

```
CREATE TABLE attacking (
    serial INT,
    player_name STRING,
    club STRING,
    position STRING,
    assists INT,
    corner_taken INT,
    offsides INT,
    dribbles INT,
    match_played INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
TBLPROPERTIES ("skip.header.line.count"="1");
```

```
LOAD DATA INPATH '/user/duh_trintin/datasets/attacking.csv' INTO TABLE attacking;
```
![image](https://github.com/duhtrintin/UCL_analysis_hive/assets/424026/9b0cd2fe-ea15-4688-8461-c3ef887162a8)

Obs.: A fim de não poluir demais a página, só será apresentado o exemplo completo da criação da tabela **attacking**. As demais tabelas estão no repositório, no arquivo: script_trabalho.sql

## Análise
### Time com o goleador mais eficiente
Para aquecer, o goleador da competição da edição da UCL 2021-22 analisada, foi o jogador do Real Madrid, Karim Benzemar, com **15** gols no total. Porém, será que ele foi o mais eficiente? No nosso esquema de dados, temos:

Buscando os 5 maiores artilheiros da competição:
```
SELECT g.club, g.player_name, g.goals
  FROM goals g
ORDER BY g.goals DESC
LIMIT 5;
```

![image](https://github.com/duhtrintin/UCL_analysis_hive/assets/424026/a81da743-492d-42f8-bd85-8227ebe7e27d)


| ATTEMPT | GOALS |
| --- | --- |
| total_attempts | goals |

* **total_attempts:** número absoluto de tentativas de arremates (No gol, fora do gol)
* **goals:** número total de gols feitos

Com apenas esses dois dados, podemos calcular uma média de acerto de cada um dos cinco jogadores melhores ranqueados no quesito número de gols e selecionar o mais eficiente.
```
WITH top_5 as (
SELECT g.player_name, g.goals
  FROM goals g
ORDER BY g.goals DESC
LIMIT 5)
SELECT att.club,
       att.player_name, 
       att.total_attempts, 
       tp.goals,
       (CAST(tp.goals AS FLOAT) / att.total_attempts) * 100 AS mean_goals
  FROM attempts att
  JOIN top_5 tp ON tp.player_name = att.player_name
ORDER BY mean_goals desc;
```
![image](https://github.com/duhtrintin/UCL_analysis_hive/assets/424026/eb417949-8122-4c17-b855-4d5c03ada396)

Então temos que nesse ranking, o goleador da competição Karim Benzemar (Real Madrid) ficou apenas no 3º lugar, ficando atrás dos jogadores Lewandowski (Bayer) e Haller (Ajax).

 
### Time composto com os melhores jogadores de defesa
Para poder chegar no resultado, foi necessário colocar peso em alguns dados, exclusivamente pessoal. 
No nosso esquema de dados, temos:

| DEFENDING | PESO |
| --- | --- |
| balls_recovered | 0.5 |
| tackles| 0.5 |
| t_won | 1 |
| t_won | 1 |

| DISCIPLINARY | PESO |
| --- | --- |
| fouls_committed | -0.5 |
| tackles| 0.5 |
| red | -2 |
| yellow | -1 |

Sendo assim, rodamos o SQL abaixo e obtivemos os primeiros jogadores no ranking de defesa, com Casemiro (Real Madrid) em 1º, seguido por Otamendi (Benfica) em 2º e Fabinho (Liverpool) em 3º.

```
SELECT club, player_name, sum(pt_br) + sum(pt_tk) + sum(pt_tw) +  sum(pt_fo) + sum(pt_rd) + sum(pt_yw) AS resultado
  FROM (
        SELECT dc.club, dc.player_name, cast(0.5 * df.balls_recoverd AS FLOAT) AS pt_br, cast(0.5 * df.tackles AS FLOAT) AS pt_tk, df.t_won AS pt_tw, cast(-0.5 * dc.fouls_committed AS FLOAT) AS pt_fo, (-2 * dc.red) AS pt_rd, (-1 * dc.yellow) AS pt_yw
          FROM defending df 
          JOIN disciplinary dc ON dc.player_name = df.player_name
         WHERE df.position IN ('Midfielder', 'Defender')
           AND df.match_played > 5
  ) t
GROUP BY club, player_name
ORDER BY resultado DESC;
```

![image](https://github.com/duhtrintin/UCL_analysis_hive/assets/424026/f3431732-58e6-4e48-84a9-7fe244382b48)

Mas será que o Real Madrid possui no geral, os melhores jogadores de defesa? Para descobrir rodamos a consulta abaixo:

```
WITH dados_top_def AS (
SELECT club, player_name, sum(pt_br) + sum(pt_tk) + sum(pt_tw) +  sum(pt_fo) + sum(pt_rd) + sum(pt_yw) AS resultado
  FROM (
        SELECT dc.club, dc.player_name, cast(0.5 * df.balls_recoverd AS FLOAT) AS pt_br, cast(0.5 * df.tackles AS FLOAT) AS pt_tk, df.t_won AS pt_tw, cast(-0.5 * dc.fouls_committed AS FLOAT) as pt_fo, (-2 * dc.red) AS pt_rd, (-1 * dc.yellow) AS pt_yw
          FROM defending df 
          JOIN disciplinary dc ON dc.player_name = df.player_name
         WHERE df.position IN ('Midfielder', 'Defender')
           AND df.match_played > 5
  ) t
GROUP BY club, player_name)
SELECT club, sum(resultado) as resultado
  FROM dados_top_def
GROUP BY club
ORDER BY resultado DESC;
```

![image](https://github.com/duhtrintin/UCL_analysis_hive/assets/424026/badbaaf4-64bf-4ded-a063-cef0f966b6fb)

E sim, o Real Madrid possui em seu plantel, campeão da UCL, os melhores jogadores de defesa.

### Time composto com os melhores jogadores de ataque
Para poder chegar no resultado, foi necessário colocar peso em alguns dados, exclusivamente pessoal. 
No nosso esquema de dados, temos:

| ATTACKING | PESO |
| --- | --- |
| assists | 2 |
| offsides | -0.5 |

| ATTEMPTS | PESO |
| --- | --- |
| total_attempts | 0.5 |
| on_target | 1 |

| GOALS | PESO |
| --- | --- |
| goals | 3 |

Sendo assim, rodamos o SQL abaixo e obtivemos os primeiros jogadores no ranking de defesa, com Benzema (Real Madrid) em 1º, seguido por Lewandowski (Bayer) em 2º e Salah (Liverpool) em 3º.

```
SELECT club, 
       player_name,
       sum(pt_ass) + sum(pt_off) + sum(pt_att) + sum(pt_ont) + sum(pt_gol) AS resultado 
  FROM (
        SELECT atk.club, atk.player_name, (2 * atk.assists) AS pt_ass, cast(-0.5 * atk.offsides AS FLOAT) AS pt_off, cast(0.5 * att.total_attempts AS FLOAT) AS pt_att, att.on_target AS pt_ont, (3 * g.goals) AS pt_gol
          FROM attacking atk 
          JOIN attempts att on att.player_name = atk.player_name 
          JOIN goals g on g.player_name = att.player_name
         WHERE atk.position in ('Midfielder', 'Forward')
           AND atk.match_played > 5
  ) t
GROUP BY club, player_name
ORDER BY resultado DESC;
```

![image](https://github.com/duhtrintin/UCL_analysis_hive/assets/424026/5d82539e-05e6-4799-beab-4576bbbaf891)

Mas uma vez, um jogador do Real Madrid se mantém na ponta do ranking. Mas será que o Real Madrid possui no geral, os melhores jogadores de ataque? Para descobrir rodamos a consulta abaixo:

```
WITH dados_top_atk AS (
    SELECT club, 
        player_name,
        sum(pt_ass) + sum(pt_off) + sum(pt_att) + sum(pt_ont) + sum(pt_gol) AS resultado 
    FROM (
          SELECT atk.club, atk.player_name, (2 * atk.assists) AS pt_ass, cast(-0.5 * atk.offsides AS FLOAT) AS pt_off, cast(0.5 * att.total_attempts AS FLOAT) as pt_att, att.on_target AS pt_ont, (3 * g.goals) AS pt_gol
            FROM attacking atk 
            JOIN attempts att ON att.player_name = atk.player_name 
            JOIN goals g ON g.player_name = att.player_name
           WHERE atk.position IN ('Midfielder', 'Forward')
             AND atk.match_played > 5
    ) t
    GROUP BY club, player_name)
SELECT club, sum(resultado) AS resultado
  FROM dados_top_atk 
GROUP BY club 
ORDER BY resultado DESC;
```
![image](https://github.com/duhtrintin/UCL_analysis_hive/assets/424026/a079e495-67b6-491c-8bc1-5b85c221e0f9)

E dessa vez não, o Real Madrid não possui em seu plantel, campeão da UCL, os melhores jogadores de ataque. Segundo o resultado da query o posto de 1º lugar foi para o Bayer, sendo que o Real Madrid ficou apenas n0 4º lugar.

## Próximos passos
Esta foi uma breve análise, mais para demonstrar o uso do ecossistema Hadoop, mais especificamente o uso do Hive. Porém, devido ao número de informações disponíveis nos datasets, poderia ser feita diversas novas análises, como por exemplo, verificar se existe uma correlação entre o número de gols marcados por um jogador e o número de assistências que ele fez. Também podemos verificar se existe uma correlação entre o número de faltas cometidas por um jogador e o número de cartões amarelos ou vermelhos que ele recebeu.


