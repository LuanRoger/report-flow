# Como o DSR orientou o desenvolvimento

<div class="deck-grid three">
  <div class="deck-card"><h2>1. Problema e motivação</h2><p>Medições dispersas e difíceis de interpretar.</p></div>
  <div class="deck-card"><h2>2. Objetivos da solução</h2><p>Unificar a entrada, analisar períodos e facilitar a consulta.</p></div>
  <div class="deck-card"><h2>3. Projeto e desenvolvimento</h2><p>Especificação da arquitetura e implementação de referência.</p></div>
  <div class="deck-card"><h2>4. Demonstração</h2><p>Execução do fluxo com medições simuladas.</p></div>
  <div class="deck-card"><h2>5. Avaliação</h2><p>Testes de ingestão, cálculo, RAG e desempenho.</p></div>
  <div class="deck-card"><h2>6. Comunicação</h2><p>Documentação da arquitetura, dos experimentos e dos resultados.</p></div>
</div>

<p class="slide-caption">Design Science Research · Peffers et al. (2007)</p>

<!--
Usei o Design Science Research para ligar o problema que eu queria resolver às decisões do projeto e ao que precisaria ser avaliado. Por exemplo, a necessidade de receber registros de mais de uma fonte se tornou um requisito de ingestão e levou à adoção de um esquema comum de medição. A implementação de referência permitiu demonstrar essas decisões funcionando juntas. Em seguida, preparei experimentos para verificar partes específicas do sistema. Vou começar mostrando o fluxo e depois volto aos testes e ao que eles permitem concluir.
-->

---

# Da coleta ao histórico de medições

<div class="eyebrow">Cenário simulado C4 · Janela de 24 horas</div>

<div class="deck-grid two">
  <div class="deck-card">
    <h2>Uma medição de oxigênio</h2>
    <dl class="reading">
      <dt>Viveiro</dt><dd>1</dd>
      <dt>Horário no cenário</dt><dd>09h00 UTC</dd>
      <dt>Valor bruto</dt><dd>2,5 mg/L</dd>
    </dl>
  </div>
  <div class="deck-card">
    <h2>O caminho no protótipo</h2>
    <ol>
      <li>Entrada manual via HTTP</li>
      <li>Validação pelo esquema comum</li>
      <li>Medição bruta armazenada no TimescaleDB</li>
    </ol>
  </div>
</div>

<p class="slide-caption">A avaliação de ingestão cobriu a entrada manual via HTTP.</p>

<!--
Para acompanhar o fluxo, escolhi um dos cenários da avaliação. O C4 simula 24 horas de medições dos quatro parâmetros e inclui uma queda de oxigênio. Aqui está um registro desse cenário, às nove horas em UTC. Na entrada manual, o serviço valida a medição e armazena o valor bruto com o horário e o viveiro. O esquema comum faz com que a análise consiga trabalhar com o mesmo formato de dados. Nos experimentos de ingestão, o caminho testado foi o HTTP. O fluxo automático com ESP32 e MQTT ficou fora da avaliação de ponta a ponta, e a importação de planilhas ficou prevista na arquitetura.
-->

---

# Da medição à análise do período

<div class="deck-grid analysis-grid">
  <img class="scenario-chart" src="/cenario-c4.svg" alt="No cenário C4, o oxigênio dissolvido caiu de 5 para 2,5 miligramas por litro entre 9 e 15 horas UTC." />
  <div class="deck-card">
    <h2>O que aparece na análise</h2>
    <ul>
      <li>Pontuação por parâmetro e do viveiro</li>
      <li>Tempo em condição desfavorável</li>
      <li>Cobertura das medições</li>
    </ul>
    <p class="metric-inline">6 h · 25% do período coberto</p>
  </div>
</div>

<p class="slide-caption">Série simulada do C4 · Oxigênio dissolvido em mg/L</p>

<!--
O serviço consulta o período solicitado e converte cada parâmetro para uma escala comum usando os respectivos valores de referência. Em seguida, agrega as medições considerando a duração. Neste cenário, a queda de oxigênio se manteve por seis horas, o que dá 25% das 24 horas cobertas, ou P_low de 0,25. A análise guarda as pontuações individuais, a pontuação geral e a cobertura. Quando há falhas de medição, elas reduzem a cobertura. Também vale consultar os parâmetros individualmente, porque uma condição desfavorável em um deles pode ficar menos aparente na média do viveiro.
-->

---

# Da análise armazenada à resposta do chat

<div class="eyebrow">Exemplo de consulta ao cenário C4</div>

<blockquote class="question">Quanto tempo durou a queda de oxigênio e que parte do período ela representou?</blockquote>

<div class="deck-flow three-steps" aria-label="Pergunta, recuperação das análises e resposta">
  <div><strong>Pergunta</strong><span>Convertida em uma representação para busca</span></div>
  <div><strong>Recuperação</strong><span>As análises mais semelhantes entram no contexto</span></div>
  <div><strong>Resposta</strong><span>O modelo usa o contexto. A interface mostra as fontes.</span></div>
</div>

<p class="slide-caption">O serviço de análise calcula as pontuações e o chat consulta os resultados armazenados.</p>

<!--
Depois de gerar a análise, posso abri-la no histórico ou fazer uma pergunta como esta no chat. É nessa etapa que entra a geração aumentada por recuperação, ou RAG. A pergunta é convertida em um embedding para buscar as análises mais semelhantes e o modelo recebe os resultados dessa busca como contexto. No C4, a análise contém a duração de seis horas e a proporção de 25% do período coberto. O cálculo já aconteceu no serviço de análise. O trabalho do chat é encontrar a informação e explicá-la com apoio nas fontes. Isso me permitiu testar a recuperação e a resposta separadamente.
-->
