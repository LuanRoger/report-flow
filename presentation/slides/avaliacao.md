# O que foi avaliado

<div class="deck-grid two">
  <div class="deck-card"><h2>Ingestão HTTP</h2><p>Persistência dos registros válidos, rejeição de entradas inválidas e duplicidade.</p></div>
  <div class="deck-card"><h2>Modelo de pontuação</h2><p>40 comparações com um script independente em oito cenários simulados, incluindo dados ausentes e eventos prolongados.</p></div>
  <div class="deck-card"><h2>Recuperação e resposta</h2><p>9 análises de um viveiro simulado. 40 perguntas em quatro categorias, com três execuções por pergunta.</p></div>
  <div class="deck-card"><h2>Desempenho</h2><p>Testes HTTP sob carga e medição separada da consulta, do cálculo e da persistência.</p></div>
</div>

<!--
Aqui saio da demonstração e passo ao conjunto de experimentos. Além da queda de oxigênio, o cálculo foi testado em cenários com eventos prolongados, medições irregulares e dados ausentes, entre outros. No chat, as quatro categorias eram consultas diretas, comparações, eventos desfavoráveis e perguntas sem informação suficiente. Cada pergunta foi executada três vezes, totalizando 120 respostas. A recuperação foi avaliada numa coleta separada, para observar se o sistema encontrava o material esperado antes de avaliar a qualidade da resposta.
-->

---

# Ingestão, cálculo e desempenho

<div class="deck-grid three">
  <div class="deck-card">
    <strong class="metric">15 de 15</strong>
    <h2>Entradas inválidas rejeitadas</h2>
    <p>Todos os registros válidos testados foram armazenados.</p>
  </div>
  <div class="deck-card">
    <strong class="metric">≈ 0</strong>
    <h2>Erro absoluto médio</h2>
    <p>As pontuações reproduziram os cálculos do script de referência.</p>
  </div>
  <div class="deck-card">
    <strong class="metric">8,91 ms</strong>
    <h2>p95 da ingestão HTTP</h2>
    <p>Teste com 50 requisições por segundo, sem falhas durante a medição.</p>
  </div>
</div>

<!--
Na ingestão, o serviço armazenou todos os registros válidos e rejeitou os 15 casos inválidos. Para o cálculo, o erro absoluto médio foi de 7,55 vezes 10 elevado a menos 16 ponto. Como o script usava as mesmas equações e configurações, o número mostra que a implementação reproduziu o modelo matemático. A adequação dessas pontuações ao cultivo é uma questão que exige dados de viveiros reais e avaliação por especialistas. No teste de carga da ingestão, a 50 requisições por segundo, 95% das requisições terminaram em até aproximadamente 8,91 milissegundos nas condições do teste.
-->

---

# O que as métricas dizem sobre o chat

| Métrica | Resultado | O que foi medido |
| --- | ---: | --- |
| Recall@5 | **98,33%** | Proporção média das fontes esperadas encontradas entre as cinco primeiras |
| Acurácia factual | **71,11%** · 64/90 respostas | Respostas com todos os fatos esperados e conclusões sustentadas pelas fontes |
| Fidelidade | **97,59%** · 364/373 afirmações | Afirmações verificáveis apoiadas pelos contextos recuperados |
| Abstenção correta | **96,67%** · 29/30 respostas | Respostas aceitas quando a base tinha informação insuficiente |

<p class="slide-caption">Recall@5 e acurácia factual calculados sobre as 90 execuções respondíveis.</p>

<!--
O Recall@5 mostra quanto das fontes esperadas aparecia entre os cinco primeiros resultados. Para contar como factualmente correta, a resposta precisava trazer todos os fatos previstos no critério, respeitar as tolerâncias numéricas e sustentar suas conclusões. Já a fidelidade olha para cada afirmação verificável feita pelo chat. A abstenção avalia se ele reconhece a falta de informação. O único caso reprovado nessa última métrica envolveu uma checagem literal que interpretou a menção a uma falha no sensor como confirmação, embora a resposta dissesse que faltavam evidências para afirmar isso.
-->

---

# Por que respostas fundamentadas podem ficar incompletas

<div class="lead"><strong>21 das 26</strong> respostas que falharam no critério factual tiveram acesso a todas as fontes esperadas.</div>

<div class="deck-grid two">
  <div class="deck-card">
    <h2>Resposta do C4 na janela de 7 dias</h2>
    <p>A duração da queda (6 h) e a proporção do período coberto (cerca de 3,57%).</p>
  </div>
  <div class="deck-card">
    <h2>O que o critério também exigia</h2>
    <p>As pontuações do oxigênio dissolvido e do viveiro.</p>
  </div>
</div>

<!--
Em 21 das 26 execuções que falharam no critério factual, todas as fontes esperadas estavam no contexto na hora de gerar a resposta. Isso ajuda a explicar por que a recuperação foi alta e a acurácia ficou em 71,11%. Neste teste, a pergunta usava uma janela de sete dias. A queda continuou durando seis horas e passou a representar cerca de 3,57% do período coberto. A resposta trouxe esses dois dados pedidos na pergunta. A referência de avaliação também exigia as pontuações do oxigênio e do viveiro, então aquela resposta ficou de fora da contagem de acertos. A fidelidade conta o que foi efetivamente afirmado. Esse caso também mostra que o resultado da acurácia depende de alinhar os fatos esperados ao que a pergunta de fato pede.
-->
