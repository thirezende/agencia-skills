---
name: "pesquisa-base-de-mercado"
description: "Constrói o banco de dados de mercado de um cliente: dores, desejos, objeções, linguagem, concorrentes, anúncios e palavras-chave, com fonte, para alimentar copy, posicionamento e mídia. Inclui radar competitivo de concorrentes, páginas, anúncios e VSLs."
---

# Pesquisa e Base de Mercado

Objetivo: tudo que o mercado fala sobre o produto do cliente e sobre o problema que ele resolve fica numa planilha organizada, com fonte. Copy, posicionamento e mídia puxam dessa base. Sem base, não escrevemos copy.

## Entrada

Ler a ficha do cliente (skill agencia-os). Confirmar: produto, ICP (quem compra e quem decide), concorrentes diretos e indiretos, região e idioma, ticket e ciclo de venda.

## Onde a base mora

Planilha (local ou Google Sheets) em `Clientes/<Cliente>/01 Pesquisa/Base de Mercado`, com estas abas:

- **Fontes** — link, tipo, data de coleta, o que rendeu
- **Dores** — dor, quem sente, frase do mercado, frequência (contagem), fonte, confiança
- **Desejos e resultados** — o que a pessoa quer alcançar, mesmo formato
- **Objeções** — por que não compra, o que trava, fonte
- **Linguagem** — palavras e frases como o mercado fala (curtas, com link da fonte)
- **Concorrentes** — oferta, preço quando público, promessa, prova, canais, pontos fracos
- **Anúncios** — anúncios ativos dos concorrentes nas bibliotecas padrão das plataformas: Meta Ad Library (facebook.com/ads/library), Google Ads Transparency Center (adstransparency.google.com), LinkedIn Ad Library e TikTok Commercial Content Library. Registrar formato, ângulo, oferta, CTA, tempo no ar quando visível e link. Fazer a coleta pelo navegador do Thiago e sempre pedir o ok antes, porque é uma tarefa pesada.
- **Palavras-chave** — termo, intenção (pesquisa, comparação, compra), volume ou tendência quando houver, fonte
- **Gatilhos de compra** — o que faz a pessoa decidir agora
- **Ângulos** — hipóteses de ângulo de copy e mídia, ligadas às linhas de dor/desejo que as sustentam

## Fontes por tipo

- Voz do cliente: avaliações (Reclame Aqui, Google Meu Negócio, marketplaces, G2, Capterra), comentários no YouTube e Instagram, Reddit, fóruns, grupos públicos, perguntas no Quora e nos Q&As de produto
- Concorrência: sites, páginas de preço, anúncios, redes, cases, vagas que revelam a estratégia
- Busca: autocomplete e "as pessoas também perguntam" do Google, Google Trends, Search Console do cliente
- Interno do cliente: conversas de vendas, perguntas do comercial, tickets de suporte, pesquisas de NPS (pedir ao cliente)

## Método

1. **Escopo**: definir 3 a 5 perguntas que a pesquisa precisa responder (ex.: por que o decisor troca de ERP? o que ele teme?).
2. **Coleta**: usar o navegador do Thiago (já logado) e a busca na web. Coletar com a fonte na mesma linha.
3. **Registro**: toda linha tem fonte, data e confiança (alta = repetido em várias fontes; média = em duas; baixa = isolada ou hipótese). Marcar claramente `[evidência]` ou `[hipótese]`.
4. **Contagem**: agrupar dores e objeções parecidas e contar quantas vezes aparecem. Frequência vale mais que opinião.
5. **Síntese** em 1 a 2 páginas na pasta: top dores, top desejos, top objeções, linguagem que mais se repete, brechas dos concorrentes, 5 a 10 ângulos de copy/mídia priorizados, palavras-chave por intenção.
6. **Ok do Thiago** na síntese antes de ela virar copy ou campanha.

## Regras

- Nada de dado sem fonte. Se não achou, escrever que não achou.
- Frases literais do mercado: curtas, só para uso interno, sempre com link. Em material publicado, reescrever com as palavras do cliente.
- Não registrar nome nem dado pessoal de pessoas físicas. Anonimizar ("gerente financeiro de indústria").
- Mercado B2B: separar quem usa, quem decide e quem paga. As dores são diferentes.
- Atualizar a base a cada ciclo (mensal para mídia ativa). Registrar o que mudou.

## Saída

Base preenchida + síntese curta + lista de lacunas (o que só o cliente consegue responder). Avisar o Thiago do que alimenta cada departamento: copy, posicionamento, mídia, redes.

## Radar competitivo

Delimite nicho e região. Compare fontes públicas datadas por promessa, prova, oferta e CTA. Para vídeos acessíveis, monte tabela de tempo inicial e final, fala, imagem, corte e função persuasiva. Informe trechos não vistos. Separe observação de hipótese. Anúncio ativo não comprova conversão. Entregue três oportunidades originais e um teste ao Maestro.

Fixe data de corte, fuso, região e consultas. Use 30 dias por padrão para pedidos recentes. Compare com os 30 anteriores se houver dados comparáveis. Para cada sinal guarde URL pública, data de publicação, data de coleta, canal, trecho curto e limite da amostra. Remova republicações e separe mídia paga de comentários espontâneos. Use Scrapling para extrair campos de HTML público permitido. Respeite limites, termos e bloqueios. Não colete identificadores pessoais.

Informe quantidade de fontes independentes e divergências. Sem base comparável, descreva ocorrência sem inferir crescimento.

Repost da mesma campanha conta como uma origem. Registre a repetição como nota, sem somar como fonte independente.
