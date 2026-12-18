# Sherlock

Skill portátil para agentes de IA. O Git guarda e distribui os arquivos. A execução exige um agente capaz de ler instruções e acessar as fontes escolhidas.

## Instalação por projeto

Extraia a pasta sherlock. Na raiz do projeto, com Python 3, execute o comando abaixo apontando para a pasta extraída. A cópia falha se o destino já existir, preservando a instalação anterior.

```sh
python3 -c "import shutil,sys; shutil.copytree(sys.argv[1], '.agents/skills/sherlock')" /caminho/para/sherlock
```

No Codex, abra uma nova sessão no projeto e chame $sherlock. Em agentes com outra convenção, coloque a pasta no diretório de skills correspondente ou peça ao agente que leia SKILL.md e siga o procedimento. Funciona também sem Git. Para compartilhar com a equipe, versione a pasta da skill conforme as regras do projeto.

## Primeira investigação

> $sherlock investigue a reputação de [marca] no setor [segmento] em [região]. Compare os últimos 7 dias completos aos 7 anteriores. Traga as fontes, uma hipótese de mídia e uma pauta orgânica.

Opcionalmente adapte examples/sherlock.json como sherlock.json na raiz. Os dados de exemplo são fictícios. Forneça as fontes reais ou habilite pesquisa no agente. Para histórico, indique uma pasta privada por projeto e autorize a gravação. Mantenha dados de clientes fora de repositórios públicos.

## Rotina semanal

Configure um agendador com acesso ao agente, às fontes e a armazenamento persistente. Use a solicitação acima com o destino de histórico. Em ambientes temporários, restaure os resultados anteriores antes da execução e salve os novos ao final. A instalação sozinha não inicia coletas. O JSON de exemplo documenta a saída para integrações independentes.

## Sherlock 2.0

No repositório da agência, copie skills/sherlock para a pasta de skills do agente. Em outro projeto, use a mesma pasta isolada. Os exemplos são fictícios. Guarde o perfil real em local privado fora do Git. Veja [protocolo e critérios](SEMANAL.md).

1. Rode `$sherlock diagnóstico` com perfil, endereço do site e fontes disponíveis.
2. Configure uma tarefa semanal no agente, por exemplo às segundas às 9h no fuso do cliente. Use uma tarefa por perfil e substitua os caminhos abaixo.
3. Para demandas avulsas use `$sherlock alerta` com o evento ou `$sherlock editorial` com o tema.

> $sherlock semanal. Leia o perfil privado em [arquivo]. Consulte fontes públicas e autorizadas. Compare os sete dias completos anteriores com os sete precedentes. Leia e grave o histórico em [pasta privada persistente]. Entregue relatório, JSON e artigo em rascunho. Informe lacunas e não publique.
