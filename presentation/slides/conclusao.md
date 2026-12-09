# Limitações e próximos passos

| Limitação observada | Continuidade do trabalho |
| --- | --- |
| Avaliação controlada com dados simulados | Usar dados reais, calibrar o modelo e validar as pontuações com especialistas |
| Interrupções de conexão podem gerar lacunas no histórico | Armazenar medições localmente e reenviar quando a comunicação voltar |
| Respostas incompletas mesmo com as fontes disponíveis | Aprimorar as instruções, verificar as respostas e alinhar a avaliação às perguntas |

<p class="slide-caption">Na leitura da análise, considere a cobertura e as pontuações individuais junto da pontuação geral.</p>

<!--
Em campo, a conexão pode cair e abrir lacunas na série. Um caminho é armazenar as medições localmente e reenviá-las preservando o horário da coleta. Quanto ao modelo, a cobertura e as pontuações individuais ajudam a interpretar a nota geral, mas a adequação das faixas, dos limiares e dos pesos ainda precisa ser avaliada com dados reais e especialistas. Para o chat, eu testaria instruções e uma etapa de verificação da resposta com as fontes, além de revisar a correspondência entre as perguntas e os fatos esperados na avaliação.
-->

---

# Contribuição do trabalho

<div class="lead">Uma arquitetura integrada e uma implementação de referência para transformar medições da água em informações consultáveis sobre o viveiro.</div>

<div class="deck-grid three">
  <div class="deck-card"><h2>Reunir</h2><p>Organizar medições em um histórico por viveiro.</p></div>
  <div class="deck-card"><h2>Analisar</h2><p>Apresentar pontuações, duração dos eventos e cobertura.</p></div>
  <div class="deck-card"><h2>Consultar</h2><p>Explorar os resultados pelo histórico ou por perguntas no chat.</p></div>
</div>

<p class="slide-caption">Obrigado. Fico à disposição para as perguntas.</p>

<!--
Voltando ao problema inicial, o trabalho mostrou em ambiente controlado como reunir medições, transformar esses registros em análises de um período e consultar os resultados por dois caminhos, o histórico e o chat. A implementação permitiu verificar a consistência do cálculo e identificar onde ainda há dificuldade para entregar respostas completas. A próxima etapa é descobrir como essas informações funcionam nas decisões do dia a dia de um viveiro real. Obrigado. Fico à disposição para as perguntas.
-->
