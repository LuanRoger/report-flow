# Defesa do TCC em Slidev

Na raiz do repositório, execute os comandos abaixo com Node.js 22.12 ou superior e pnpm.

```sh
cd presentation
pnpm install --frozen-lockfile
pnpm dev
```

Abra o modo apresentador em `http://localhost:3030/presenter`. As sugestões de fala ficam no último comentário HTML de cada slide, nos arquivos em `slides/` e na capa em `slides.md`.

Execute `pnpm build` para gerar a apresentação estática em `dist/`.

O gráfico apresenta os dados simulados do [cenário C4](../apps/evaluation/config/scenarios/c4-critical-event.json) em horas UTC. A capa usa a assinatura horizontal colorida da [identidade visual oficial da UFC — Campus de Russas](https://russas.ufc.br/pt/identidade-visual-ufc-campus-russas).
