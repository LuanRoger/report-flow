# Como entender o que aconteceu no viveiro?

<div class="lead">As medições podem estar espalhadas entre sensores, registros manuais, planilhas e sistemas externos.</div>

<div class="deck-grid two">
  <div class="deck-card">
    <h2>Reunir o histórico</h2>
    <p>Encontrar as medições do viveiro e do período de interesse.</p>
  </div>
  <div class="deck-card">
    <h2>Interpretar as condições</h2>
    <p>Entender quais parâmetros variaram e quanto tempo permaneceram em condições desfavoráveis.</p>
  </div>
</div>

<p class="slide-caption">Conversas exploratórias com dois produtores locais e um responsável por um laboratório de análise da água.</p>

<!--
Imagine que um produtor queira entender o que aconteceu em um viveiro ao longo de uma semana. Antes de interpretar os valores, ele pode precisar procurar os registros em fontes diferentes e conferir se correspondem ao mesmo período. Nas conversas informais com dois produtores e um responsável por um laboratório de análise da água, apareceram duas necessidades que orientaram a proposta. A primeira foi facilitar a leitura dos parâmetros por meio de pontuações. A segunda foi aceitar medições manuais, considerando que alguns registros eram mantidos em papel. O trabalho partiu dessa dificuldade de acesso e interpretação.
-->

---

# Uma arquitetura para acompanhar a qualidade da água

<div class="deck-flow" aria-label="Coleta, ingestão e armazenamento, análise temporal e consulta">
  <div><strong>Coleta</strong><span>Medições de diferentes fontes</span></div>
  <div><strong>Ingestão e armazenamento</strong><span>Validação e histórico por viveiro</span></div>
  <div><strong>Análise temporal</strong><span>Pontuações, duração e cobertura</span></div>
  <div><strong>Consulta</strong><span>Histórico de análises e chat com fontes</span></div>
</div>

<div class="parameter-list">
  <span>Temperatura</span><span>pH</span><span>Salinidade</span><span>Oxigênio dissolvido</span>
</div>

<!--
A proposta integra as etapas que vão da medição à consulta. Primeiro, as medições passam por um contrato comum e ficam disponíveis em um histórico por viveiro. Depois, o serviço de análise calcula pontuações para temperatura, pH, salinidade e oxigênio dissolvido e registra a duração das condições desfavoráveis e a cobertura. O produtor pode consultar a análise diretamente ou fazer uma pergunta sobre ela no chat. Vou mostrar como desenvolvi essa arquitetura e depois seguir uma janela simulada pelas mesmas etapas.
-->
