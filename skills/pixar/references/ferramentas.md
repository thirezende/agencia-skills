# Ferramentas de produção

## After Effects
Use para composições editáveis, tipografia, logo animation, máscaras e controle fino de timing. Organize master, pré-composições, controles nomeados e assets vinculados. Escolha expressões para comportamento animado e JSX para montar, parametrizar ou replicar composições. Teste o JSX em projeto de trabalho com um caso representativo, agrupando mudanças em uma operação de desfazer e informando dependências. Defina também a composição e o preset de saída.

## Remotion e FFmpeg
Use Remotion para composições parametrizadas e FFmpeg para inspeção, transcodificação, áudio e exportação. Modele dados por peça com IDs estáveis, valide campos e assets antes do lote e mantenha fps e dimensões explícitos. Dirija a animação por frame e verifique a composição no Studio ou via render de prévia. Confira metadados de saída com ffprobe. Evite recodificações intermediárias desnecessárias. Para lotes, registre falhas por item e permita repetir somente os renders pendentes.

## HeyGen
Use quando o projeto exigir cenas com avatar, locução, tradução ou sincronização labial. Prepare roteiro por cena, nomes e pronúncias, idioma, pausas e marcações de tempo. Use avatar, voz e imagens autorizados para o projeto. Confirme permissões e condições de uso antes de enviar material ou consumir créditos. Revise uma cena curta antes de gerar o conjunto e confira pronúncia, sincronismo, enquadramento e legendas. Integre as cenas ao acabamento gráfico e sonoro do projeto.

## Figma e Illustrator
Use para preparar layouts e vetores. Separe em camadas apenas os elementos que precisam de movimento independente. Nomeie grupos, preserve alinhamento e escala, mantenha um original editável e confira textos, fontes, máscaras, strokes e efeitos após importar no destino. Prepare uma exportação de referência estática para comparar enquadramento, hierarquia e cor.

## Rive, Lottie e SVG
Use Rive para estados e interações, Lottie para animações vetoriais com player compatível e SVG para movimento vetorial integrado à página. Verifique suporte aos recursos do runtime e teste no navegador-alvo. Preserve viewBox, proporções, comportamento responsivo e integração com rolagem ou gatilhos. Respeite as preferências de movimento reduzido e garanta leitura das informações essenciais com as animações desativadas.

## DaVinci Resolve e Premiere
Use para montagem, finalização, revisão de cor, mixagem e legendas. Confira a interpretação de fps, cor e transparência dos arquivos de origem, sincronize áudio e imagem e valide diálogo, trilha, efeitos e legendas no export. Gere versões a partir da montagem aprovada de acordo com os requisitos de cada canal.

## Referência de organização
Consulte o [guia do Remotion no GitHub](https://github.com/remotion-dev/codex-plugin/blob/main/skills/remotion-best-practices/SKILL.md) quando produzir em Remotion. Use a documentação oficial da versão efetivamente disponível quando APIs, formatos ou recursos variarem.
