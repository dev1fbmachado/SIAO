# SIAO — Sistema Inteligente de Apoio Operacional

Aplicativo Android que apoia profissionais de campo na produção de
documentos técnicos com fundamentação normativa.

Este repositório é o ponto de distribuição do aplicativo. **O código-fonte
é privado.**

## O problema

Depois do atendimento vem o documento, e o documento tem exigências
próprias: descrever o fato com precisão e apontar em que norma cada
providência se apoia. Ele costuma ser escrito no fim do turno, muitas
vezes depois de vários atendimentos seguidos. Um item esquecido ou uma
providência sem fundamentação gera retrabalho e expõe quem assinou.

O SIAO aponta o que está faltando — e mostra a norma que exige aquilo,
dentro do conjunto de normas já cadastrado.

## Decisões de arquitetura

**A IA não decide nada.** Um motor de regras determinístico, sem rede e
sem chamada de modelo, resolve toda a análise normativa: diante da mesma
situação, a mesma resposta, sempre. Ele é incapaz de apontar uma exigência
sem a referência normativa cadastrada que a sustente — travado no código e
protegido por teste. O modelo de linguagem entra depois, apenas para
redigir.

**Nada é exportado sem revisão humana.** É regra de arquitetura, não opção
de configuração.

**Os dados ficam no aparelho.** Banco cifrado em repouso, chave no cofre
do Android, desbloqueio exigido a cada abertura. Não há banco de
ocorrências em nuvem.

**A identificação de pessoas é descartada por procedimento travado por
teste** — um teste que falha quando uma coluna nova aparece sem decisão,
em vez de deixar passar em silêncio.

**A geração de texto passa por serviço intermediário próprio**, com o
provedor configurado para não reter o conteúdo enviado.

## Engenharia

- TypeScript, React Native, SQLite cifrado, serviço em borda
- Decisões de arquitetura versionadas em documento, com objetivo, impacto
  e alternativas rejeitadas
- Bateria de aceitação medida contra o modelo real a cada alteração de
  prompt
- Teste de injeção de prompt com vetores documentados
- Verificação automática que impede dado real de entrar no repositório

## Estado

Em desenvolvimento ativo, com versão distribuível assinada em uso para
testes.

| Parte | Estado |
|---|---|
| Registro do atendimento, modo guiado, revisão e exportação em texto | em uso para testes |
| Redação assistida por modelo de linguagem | em uso para testes |
| Motor de regras e pendências com fundamentação | no aplicativo; o conjunto de normas cadastradas está sendo ampliado |
| Cópia de segurança cifrada e restauração | em desenvolvimento |

Funcionalidade em construção não é anunciada como pronta.

## Privacidade

- [Política de privacidade](https://siaoapp.lovable.app/privacidade)
- [Termos de uso](https://siaoapp.lovable.app/termos)
