# Protocolo semanal

Comece pelas frentes de investigação do SKILL.md. Para cada frente registre mudança verificável, estabilidade observada ou falta de cobertura. Compare a proposta da marca com o que o público reconhece e com a oferta dos concorrentes. Adapte a seleção de canais ao negócio, como mapas para comércio local ou publicações técnicas para indústria.

## Busca e autoridade

- Agrupe consultas por intenção e associe cada grupo a uma URL. No Search Console autorizado, compare cliques, impressões, CTR e posição por página, país e dispositivo. Separe marca de buscas genéricas. Sem acesso, use resultados públicos datados como amostra e omita métricas privadas.
- Revise páginas que perderam demanda, termos com impressões e poucos cliques, links internos, informações desatualizadas e fontes externas que citam a marca. Verifique sazonalidade antes de recomendar mudanças.
- Para respostas de IA, repita perguntas neutras fixas do público. Registre pergunta, mecanismo, data, contexto, menção e URLs citadas. Só conte respostas efetivamente observadas. Separe citação de menção. Uma amostra não representa todas as respostas futuras.

## Editorial

Priorize por relevância ao cliente, qualidade da evidência, prazo e esforço. Por padrão proponha até três pautas de blog, cinco ideias sociais, uma atualização, um teste de mídia e uma análise competitiva. Respeite as metas configuradas. Explique cortes por falta de evidência. Relacione cada proposta ao sinal, público, intenção, canal, próximo passo e indicador.

Para a melhor pauta sustentada, produza um artigo completo em Markdown. Se uma página já atende à intenção, entregue a versão revisada e identifique a URL. Inclua título de busca, descrição, slug, H1, resposta direta, subtítulos, exemplo concreto, fontes vinculadas e CTA adequado à etapa de compra. Sugira links internos verificados. Revise precisão, originalidade, voz e utilidade. Não invente experiência pessoal, dados ou links. Evite repetição artificial de palavras-chave. Não garanta ranqueamento.

Entregue rascunhos para revisão. Se disponíveis, encaminhe no relatório briefing ao Pulitzer, distribuição ao Blogueirinho, teste ao Money Maker e plano de mensuração ao Analytics. Observe as aprovações locais.

## Sherlock Score v2

Indicador interno opcional. Fixe no diagnóstico listas, amostra mínima, região e método por dimensão. Calcule 100 vezes sucessos divididos por observações elegíveis em cada painel completo. Mostre frações e fonte.

| Peso | Painel | Sucesso |
|---|---|---|
|25%|Consultas orgânicas fixas|Domínio entre os dez primeiros|
|20%|Fontes setoriais independentes monitoradas|Citação editorial da marca|
|20%|Avaliações válidas de 1 a 5 no período|Nota 4 ou 5|
|15%|Páginas prioritárias|Informação atual, intenção atendida e fontes verificadas|
|10%|Respostas de IA do painel|Citação do domínio|
|10%|Consultas competitivas fixas|Marca acima de todos os rivais monitorados|

Some as notas multiplicadas pelos pesos e arredonde apenas no fim a uma casa. Sem cobertura integral, denominador válido ou amostra mínima, use null na dimensão e no total. Não compare painéis alterados. O índice serve para acompanhar o próprio cliente.

## Registro

No JSON, preencha editorial com objetos contendo tipo, sinal_id, proposta, indicador e texto_markdown quando houver artigo. Em score.dimensoes use objetos com nome, peso, sucessos, total, fonte e nota. Liste limitações em lacunas. No relatório destaque as três decisões prioritárias, responsáveis sugeridos e data da próxima revisão. Preserve versões e registre o que chegou a ser publicado somente com confirmação.
