# SIAO

Aplicativo Android de apoio à produção de documentação técnica em atividade operacional de segurança pública. O profissional registra o atendimento; o sistema organiza o que foi informado, aponta o que falta e ajuda a redigir. O profissional revisa e decide o que sai.

Projeto independente, em uso para testes. Este repositório é a vitrine pública do projeto; o código-fonte fica em repositório privado.

---

## O problema

Quem trabalha em campo escreve documentos técnicos sob pressão de tempo, muitas vezes no fim de um atendimento longo, e cada documento precisa estar completo e fundamentado. Esquecer uma providência ou registrar um fato de forma imprecisa gera retrabalho e expõe quem assina.

O SIAO nasceu de mais de sete anos vivendo esse problema por dentro.

## Princípios de projeto

**A IA não decide.** O que é obrigatório e o que está faltando é resolvido por um motor de regras determinístico, que roda no próprio aparelho, sem rede e sem chamar modelo de linguagem. Ele não consegue apontar uma exigência sem a referência cadastrada que a sustenta.

**A IA redige, e só depois.** O modelo de linguagem entra para compreender o texto de entrada e redigir a partir do que já foi registrado e confirmado. Ele fica atrás de um serviço intermediário próprio, e nenhuma chave de provedor viaja dentro do aplicativo.

**O sistema nunca inventa fato.** Informação ausente é perguntada ou registrada como ausente, nunca preenchida por suposição. Toda informação carrega a sua origem.

**Pendência sinaliza, não bloqueia.** O profissional pode concluir o trabalho com pendências abertas. A decisão é dele.

**Nada sai sem revisão humana.**

## Privacidade por desenho

- Banco de dados local cifrado, com a chave guardada no cofre do próprio sistema Android.
- Nenhum dado de atendimento é armazenado em nuvem. O texto enviado ao modelo para redação passa pelo serviço intermediário, e o provedor é configurado para não retê-lo.
- A identificação das pessoas envolvidas é descartada de forma irreversível ao fim do turno de trabalho. Um teste automatizado percorre o banco inteiro depois do descarte e falha se algum dado escapou, inclusive quando aparece uma coluna nova sem decisão registrada sobre ela.
- Trilha de auditoria encadeada por hash, gravada na mesma transação da operação auditada.
- Termo de consentimento exigido antes de qualquer uso, e o texto dele só afirma o que o aplicativo de fato faz.

## Como o projeto é construído

- **Documentação antes do código.** Princípios, decisões de arquitetura, especificação técnica, esquema do banco e contrato com a camada de IA são documentos versionados e normativos. Toda decisão fica registrada com motivo e impacto.
- **Testes que travam regressão.** Mais de 140 arquivos de teste automatizado, com os repositórios testados contra SQLite real.
- **IA medida, não presumida.** Cada mudança no texto enviado ao modelo passa por uma bateria de casos executada contra o modelo real, com resultado em número e custo por execução conhecido. A resistência a injeção de prompt foi testada com vetores escritos, e o resultado ficou documentado.
- **Nenhum dado real no repositório.** Uma verificação automática roda antes de cada envio e barra termos reais; todo dado de teste é inventado.
- **Release conferido.** Versão e identidade do pacote são conferidas no próprio APK antes da distribuição, que é assinada com chave própria.
- Mais de 260 revisões versionadas.

## Tecnologia

TypeScript (modo estrito) · React Native / Expo · SQLite cifrado (SQLCipher) · serviço intermediário em Cloudflare Workers · modelo de linguagem via API

## Estado atual

| Parte | Estado |
|---|---|
| Registro do turno e do atendimento, modo guiado, revisão e exportação em texto | em uso para testes |
| Redação assistida por modelo de linguagem | em uso para testes |
| Motor de regras determinístico | em desenvolvimento |
| Cópia de segurança cifrada e restauração | em desenvolvimento |

O SIAO não substitui o profissional e não escreve o documento sozinho: ele organiza, aponta e ajuda a redigir. Quem revisa e assina é sempre uma pessoa.

---

Projeto e desenvolvimento: Flávio Machado.
