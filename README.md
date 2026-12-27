# Dashboard de Gestão Universitária - Power BI

📊 Painel interativo desenvolvido em Power BI para acompanhamento acadêmico e financeiro de uma universidade (base com dados fictícios), estruturado em múltiplas páginas:  Campus, Alunos, Financeiro e Geral.

Projeto desenvolvido durante o curso técnico do Professor Danilo Maciel. A página Geral (inadimplência por curso/campus e % de DP) foi feita de forma autônoma como desafio prático.

Principais visões do relatório
- 🏫**Campus**: Média de idade por curso, alunos sem diploma, matrículas por campus e turno, e percentual de faturamento por curso.
- 👨🏼‍🎓**Alunos**: Consulta individual por matrícula, campus e curso, exibindo ficha do aluno, status de diploma e histórico de DP.
- 💸**Financeiro**: Acompanhamento de inadimplência por campus, faturamento total e análise por forma de pagamento (PIX, Crédito e Débito)
- 🧮 **Geral**: Visão consolidada de ativos vs inadimplentes por curso e campus, e percentual de alunos com DP.

**Modelagem de dados**: 
Modelo com a tabela FATO_BASE conectada às dimensões dim_alunos, dim_campus, dim_cursos, dim_diploma, dim_dps, dim_estagio, dim_exatas_humanas, dim_forma_pgto, dim_genero, dim_pcd, dim_situacao e dim_turno, além de tabelas dedicadas para medidas DAX (MEDIDAS, MEDIDAS ALUNOS e MEDIDAS GERAL).

Arquivos no repositório
- Arquivo .pbix do projeto
- Prints das páginas do dashboard (Campus, Alunos, Financeiro, Geral) e da exibição do modelo
