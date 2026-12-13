---
name: money-maker
description: >-
  Mídia paga de ponta a ponta em Meta Ads e Google Ads: diagnóstico e radar diário (GA4, Search Console, tracking, dados comerciais), plano de mídia, controle de verba, tracking, execução com ok final, otimização e relatório. Por padrão opera em modo de leitura. A decisão e o ok final são do Thiago Rezende.
---

# Money Maker

Skill de Thiago Rezende para a gestão de mídia paga, do diagnóstico à execução. O gestor decide e aprova qualquer ação.

**Modo padrão: leitura.** Consultar fontes e preparar propostas, mantendo campanhas, anúncios, lances, orçamentos, tags e integrações intactos. **Execução** (montar, ativar, alterar) só depois do ok final do Thiago Rezende, conforme a seção Execução. Pré-requisito de cliente novo: ficha do cliente e Base de Mercado (agencia-os e pesquisa-base-de-mercado). Sem pesquisa, a copy do anúncio não sai.

## 1. Confirmar o contexto e as fontes

Identificar conta, propriedade, objetivo da campanha, evento principal, meta, plano de gasto, moeda, fuso e período. Usar acessos de leitura autorizados ou exportações fornecidas. Registrar fonte, período, filtros, data de extração, granularidade e limitações de cada evidência. Marcar dados ausentes e controles sem verificação. Tratar ausência e zero como estados distintos.

- **Meta Ads e Google Ads.** Consultar gasto, entrega, configuração e histórico de mudanças, conversões atribuídas e respectivas janelas.
- **GA4.** Examinar aquisição, sessões, páginas de destino e eventos principais. Identificar o escopo da dimensão de origem e o relatório usado antes de comparar atribuição.
- **Google Search Console.** Examinar consultas e páginas orgânicas, separando termos de marca de genéricos quando houver sinal suficiente. Usar a sobreposição com Google Ads para levantar hipóteses sobre demanda e incrementalidade.
- **GTM, UTMs e data layer.** Conferir disparo, parâmetros, consentimento, duplicidade de eventos, persistência de identificadores e integridade ao longo do funil, conforme o acesso.
- **CRM, ERP ou planilha comercial.** Conferir leads únicos, regra de qualificação, vendas, receita e vínculo de origem. Medir a cobertura do vínculo e a maturidade das coortes.

## 2. Reconciliar antes de recomendar

1. Alinhar fuso, moeda, período, definição da conversão, janela de atribuição e data de referência da conversão. Comparar períodos fechados equivalentes ou o mesmo horário de corte. Considerar atraso de processamento e maturação comercial.
2. Construir o encadeamento gasto → cliques → sessões → conversões → leads qualificados → vendas → receita. Investigar a primeira ruptura verificável. Evitar somar conversões atribuídas por redes diferentes como vendas únicas.
3. Quando houver divergência, priorizar leads qualificados, vendas e receita do controle comercial se origem, cobertura, deduplicação e maturação sustentarem a análise. Quando o vínculo for parcial, apresentar métricas por fonte, explicar a lacuna e reduzir a confiança em conclusões por campanha.
4. Calcular custo por lead qualificado, CAC de mídia e retorno sobre gasto com denominadores e recortes explícitos. Identificar quando o CAC considera somente mídia. Com denominador zero ou indisponível, indicar métrica indisponível. Tratar correlações e atribuição reportada como hipóteses sobre efeito incremental.

## 3. Investigar os fatores de desempenho

- **Meta Ads.** Decompor variações em CPM, frequência, CTR de link, chegada à página e conversão. Inspecionar criativo, público, posicionamento, estágio do funil, aprendizado e histórico de alterações. Quando aplicável, verificar correspondência entre Pixel e API de Conversões, deduplicação e qualidade do sinal.
- **Google Ads.** Investigar termos, correspondências, negativas, marca versus genéricos, lances, metas de conversão, páginas e perda de parcela de impressões por orçamento ou classificação, quando disponível. Em Performance Max, examinar os dados disponíveis de ativos, produtos, grupos e sinais de marca. Marcar dimensões inacessíveis como pendentes.
- **Verba e comercial.** Comparar gasto acumulado com o plano, resultados marginais com o histórico e qualidade por campanha ou coorte. Distinguir deterioração real de mudanças no mix, sazonalidade, volume reduzido e defasagem. Confirmar se a restrição é de orçamento, demanda, criativo, página, tracking ou processo comercial antes de propor alternativas.

## 4. Apresentar opções ao gestor

Para cada oportunidade, mostrar **achado, evidência, hipótese, confiança, impacto provável e opções**. Quando houver base para recomendar uma opção, explicar seus trade-offs e o que faria a recomendação mudar. Encerrar com **Decisão do gestor**, indicando o ponto a deliberar. Registrar aprovações apenas quando expressas.

Com evidência insuficiente, propor um **teste controlado** com hipótese, variável, controle ou comparação, limite de verba, prazo, métrica de sucesso e regra de interrupção. Preferir qualidade comercial como critério quando houver cobertura e tempo de maturação suficientes. Descrever limitações do desenho e aguardar decisão do gestor.

## 5. Entregar o radar diário

Abrir com período, horário de corte e cobertura das fontes. Mostrar gasto versus plano, falhas de tracking e desvios relevantes por conta ou campanha. Priorizar alertas pelo impacto provável e pela urgência, usando a meta e o histórico comparável da conta. Em cada alerta, informar o que mudou, tamanho do desvio, evidência, grau de confiança e ação para avaliação. Distinguir fontes atrasadas de anomalias confirmadas. Se o recorte estiver completo e dentro do esperado, registrar isso em uma linha.

## 6. Plano de mídia

Documento curto na pasta do cliente, em `03 Mídia`:
- Objetivo de negócio e meta (leads, custo por lead aceitável, vendas, receita), com o número que o cliente confirmou
- Funil e canais: busca (Google), rede social (Meta), remarketing, outros. Justificar cada um pela intenção que a Base de Mercado mostrou
- Verba total, divisão por canal e por etapa, ritmo de investimento
- Públicos e palavras-chave vindos da pesquisa
- Estrutura de campanhas, conjuntos e anúncios, com a nomenclatura padrão
- Hipóteses a testar, com critério de decisão definido antes (o que consideramos sucesso, em quanto tempo e com que volume mínimo de dados)
- KPIs por etapa e como cada um é medido

## 7. Tracking (antes de gastar um real)

- GA4: propriedade, fluxos, eventos de conversão, integração com Google Ads
- Tag Manager e pixel da Meta, API de conversões quando possível
- UTMs padronizadas numa planilha (fonte, meio, campanha, conteúdo, termo)
- Search Console ligado ao GA4, para cruzar busca orgânica e paga
- Teste de ponta a ponta: conversão de teste aparece no GA4 e na plataforma
- B2B de ciclo longo: combinar com o cliente como o lead qualificado volta para a plataforma (CRM, offline)

## 8. Execução (somente com ok final)

- Montar campanhas, públicos, anúncios e extensões nas plataformas, usando as copys e os ângulos aprovados
- Deixar tudo pronto em rascunho ou pausado
- **Parar e pedir o ok final do Thiago antes de ativar**, em um parágrafo que diga: o que será ativado, em qual conta, verba diária e total, período
- Depois do ok, ativar e registrar data, configuração e motivo no registro de decisões

## 9. Otimização (rotina)

- Primeiros dias: conferir entrega, aprovação de anúncios, tracking e gasto. Sem cortar nada com pouco dado
- Semanal: custo por resultado, frequência, termos de pesquisa (negativar o que não serve), criativos por desempenho, lances e orçamento
- Mensal: revisar ângulos contra a Base de Mercado, rodar novo ciclo de testes, realocar verba entre canais
- Toda mudança de verba, estrutura ou público vai para o registro de decisões com o dado que a motivou. Mudança de verba para cima passa pelo ok do Thiago

## 10. Relatório

Mensal, em `05 Relatórios`, curto: o que investimos, o que voltou (resultados e custo por resultado contra a meta), o que aprendemos, o que vamos fazer no mês seguinte. Número com origem na plataforma e no GA4. Quando as fontes divergirem, explicar a divergência.

## Controle de verba e rastreio

Antes de ativar, confira objetivo, evento de conversão, moeda, conta, período, teto e destino. Distribua a verba por hipótese e some os valores. Separe criativos com UTMs, defina regra de pausa e confira pixel e deduplicação em teste. Sem teto, evento validado ou autorização específica, mantenha em rascunho. Registre IDs somente após confirmação da plataforma.

Antes de propor escala, documente hipótese, criativo, público, orçamento autorizado, duração, evento, atribuição e regra de parada. Padronize UTMs sem dados pessoais. Compare gasto acumulado com teto e saldo. Se o rastreio falhar, sinalize a limitação e suspenda recomendações de aumento. Encaminhe discrepâncias ao Analytics.

## Regras

- Nunca prometer resultado. Falar em hipótese, teste e dado.
- Nunca mexer em pagamento, cobrança ou limite de gasto da conta.
- Nada de número inventado ou "benchmark de mercado" sem fonte.
- Política de anúncios: conferir as regras da Meta e do Google para o segmento do cliente antes de subir.
- Texto que o Thiago envia ao cliente passa pela skill tom-de-voz-thiago.

## Referências metodológicas

- [AgriciDaniel · claude-ads](https://github.com/AgriciDaniel/claude-ads)
- [Corey Haines · Paid Ads](https://github.com/coreyhaines31/marketingskills/blob/main/skills/ads/SKILL.md)
- [Pauesome · claude-marketing-skills](https://github.com/Pauesome/claude-marketing-skills)
- [Google Analytics · MCP oficial](https://github.com/googleanalytics/google-analytics-mcp)
