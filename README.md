# Monolitos e microsserviços em malha aberta

Artigo produzido em 2026 nas disciplinas de **Computação Paralela e Distribuída** e **Tópicos Especiais: Análise Visual de Dados**.

**Autores** · Diogo Mascarenhas Ferreira Santos e João Pedro Eduardo Silva Ferreira.

## Resumo

Este trabalho compara o comportamento temporal, a vazão útil e a confiabilidade operacional do *Spring PetClinic REST* (monolito) e do *Spring PetClinic Microservices* (microsserviços) sob carga mista em malha aberta. Utilizaram-se contêineres *Docker* e uma instância externa do *MySQL*. Com o *Grafana k6*, simularam-se cinco operações simultâneas à taxa total de 12 chegadas/s. Em 20 rodadas de 300 s, dez por implementação, concluíram-se 72.073 requisições. Adotou-se a rodada como unidade de inferência. Empregaram-se o teste de Shapiro–Wilk, o teste U bilateral de Mann–Whitney com correção de Holm–Bonferroni para oito métricas, o delta de Cliff (δ) e o estimador de Hodges–Lehmann. Não se registraram erros ou descartes. A vazão útil mediana foi de 12,013 req/s no monolito e 12,010 req/s nos microsserviços (p ajustado = 1,000). Os três percentis de latência diferiram entre os grupos (p ajustado = 0,001461 e |δ| = 1,000). Nos microsserviços e no monolito, respectivamente, as medianas foram de 23,34 e 19,65 ms em p50, 60,11 e 74,15 ms em p95 e 99,42 e 88,90 ms em p99. Os deslocamentos estimados em relação ao monolito foram de +3,71, −14,27 e +10,70 ms, nessa ordem. Entre a primeira e a última janela de 30 s, o p95 diminuiu de 57,5% a 87,9% nas cinco operações dos microsserviços. No monolito, aumentou 275,9% na consulta de proprietário e 82,1% no cadastro de animal. No recorte exploratório de 60 a 300 s, a mediana do p99 foi menor nos microsserviços (61,94 contra 89,33 ms). Conclui-se que a comparação depende do percentil e da janela de observação.

**Palavras-chave** · Microsserviços, arquitetura monolítica, testes de carga, latência de cauda, estatística não paramétrica.

## Repositórios relacionados

- Aplicação monolítica original do [Spring PetClinic REST](https://github.com/spring-petclinic/spring-petclinic-rest).
- Aplicação original em microsserviços do [Spring PetClinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices).
- [Infraestrutura do benchmark](https://github.com/diogomasc/petclinic-benchmark-infra).
- [Análise dos dados do benchmark](https://github.com/diogomasc/petclinic-benchmark-data-analysis).
