# Fatores associados à contratação de depósito a prazo em campanhas de telemarketing bancário

MVP da pós-graduação em Data Science e Analytics (PUC-Rio Digital) — análise exploratória e pré-processamento de dados. O notebook é o relatório do trabalho: reúne código, resultados, interpretações, decisões e limitações. Não há treinamento nem comparação de modelos de aprendizado de máquina nesta etapa.

**Autor:** Victor Lanes

## Problema

Campanhas de telemarketing bancário têm custo operacional por ligação e tempo de equipe limitado. Entender quais características dos clientes e da abordagem se associam à aceitação da oferta ajuda a priorizar contatos com maior probabilidade de sucesso e a aumentar o retorno da campanha.

Cada linha da base representa um cliente contatado por telefone, com suas características pessoais e financeiras e os dados da abordagem. A variável alvo é `y`, que indica se o cliente contratou o depósito a prazo (`yes`) ou não (`no`). Um uso preditivo futuro seria um problema de classificação binária.

## Perguntas investigadas

- **H1 (perfil financeiro):** clientes com maior saldo em conta (`balance`) e sem empréstimo pessoal (`loan = no`) apresentam maior taxa de contratação?
- **H2 (dinâmica da abordagem):** a duração da ligação (`duration`) e o mês do contato (`month`) se associam à contratação?

A análise é observacional: identifica associações, sem provar causalidade. A duração da ligação só é conhecida depois do contato, o que limita seu uso para decidir quem contatar.

## Dados

- **Base:** Bank Marketing, UCI Machine Learning Repository — https://archive.ics.uci.edu/dataset/222/bank+marketing
- **Arquivo utilizado:** `bank-full.csv`, obtido em 19/12/2026, sem recortes: 45.211 linhas e 17 colunas.
- Segundo a documentação do repositório, os dados referem-se a campanhas de telemarketing de um banco português realizadas entre maio de 2008 e novembro de 2010.
- **Licença:** CC BY 4.0 (Creative Commons Attribution 4.0 International), com crédito à fonte abaixo.
- A obtenção é reproduzível: a célula de carregamento da seção 3 do notebook baixa o arquivo compactado diretamente do UCI, extrai o `bank-full.csv` e preserva uma cópia fiel da origem, sem depender de arquivos locais ou credenciais.

## Como executar

1. Abra o notebook no Google Colab: https://colab.research.google.com/drive/19BNryxnaSxWeqXsHKrnCkHaBbHimELdk?usp=sharing
2. Use **Ambiente de execução → Reiniciar e executar tudo** para rodar o notebook do início ao fim.
3. A base é baixada automaticamente na seção 3; nenhum arquivo local é necessário.

Bibliotecas utilizadas: pandas, NumPy, Matplotlib, seaborn, scikit-learn e SciPy (versões registradas na seção 3 do notebook).

## Estrutura do notebook

1. **Problema e perguntas** — contexto, objetivo, H1 e H2, premissas e limites.
2. **Fonte e significado dos dados** — proveniência, acesso e dicionário das 17 variáveis.
3. **Ambiente e carregamento** — versões, download reproduzível e cópia fiel da origem.
4. **Análise exploratória** — dimensões, tipos e qualidade; estatísticas descritivas; distribuições e relações (Figuras 1 a 5, cada uma com achado, evidência e relação com H1/H2).
5. **Pré-processamento e decisões** — plano e prevenção de vazamento, decisões D1–D3 e estado final dos dados.
6. **Respostas e conclusão** — resposta a H1 e H2 com evidências, limitações, perguntas em aberto e próximos passos; referências e declaração de uso de IA.
7. **Checklist de entrega** — localização de cada item exigido no notebook.

## Decisões de pré-processamento

- **D1 — Retirar `duration` da visão preditiva:** a duração só é conhecida após a ligação; mantê-la causaria vazamento de dados (*data leakage*) em um modelo de priorização de contatos.
- **D2 — Recodificar `pdays = -1` como ausência:** o valor `-1` indica que o cliente nunca foi contatado em campanha anterior, não uma medida de dias.
- **D3 — Tratar os extremos de `balance`:** winsorização com limites calculados apenas no conjunto de treino, após comparação de alternativas.

A divisão estratificada em treino e teste é feita antes de qualquer transformação que aprenda parâmetros, para evitar vazamento.

## Principais achados (descritivos)

- A variável alvo é desbalanceada: apenas 11,7% dos clientes contrataram (`y = yes`).
- **H1:** a taxa de contratação cresce com o saldo entre clientes sem empréstimo pessoal (de 7,6% no 1º quartil para 17,1% no 4º) e é menor entre quem tem empréstimo em todas as faixas (6,7% no total, contra 12,7% sem empréstimo).
- **H2:** ligações que terminaram em contratação foram mais longas (mediana de 426 s contra 164 s), e a taxa varia muito com o mês (6,7% em maio, mês com mais contatos, e acima de 40% em março, setembro, outubro e dezembro, meses com poucos contatos).

São associações observacionais, sem controle de outras variáveis nem testes estatísticos formais — limitações e próximos passos estão detalhados na seção 6 do notebook.

## Referências

- Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
- Moro, S., Cortez, P., & Rita, P. (2014). A data-driven approach to predict the success of bank telemarketing. *Decision Support Systems*, 62, 22–31.
