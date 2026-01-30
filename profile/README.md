# Pais Amados

**Organize o cuidado dos seus pais e saiba o que fazer, sem invadir a privacidade.**

App familiar para organizar o cuidado de idosos: histórico em texto, comunicação simples e IA para apoiar decisões. **Texto-first.** Sem vigilância. Sem rastreamento.

---

## O que é

O Pais Amados ajuda filhos e familiares a **centralizar informações** sobre o cuidado dos pais idosos (consultas, sintomas, decisões), **se comunicar** com eles e **receber sugestões** da IA — enquanto o idoso usa uma versão enxuta do app: lembretes, respostas rápidas e um **botão de pedir ajuda**.

**Objetivo:** reduzir estresse do cuidador, melhorar decisões e manter a autonomia do idoso.

---

## Quem usa

| Papel | O que faz |
|-------|-----------|
| **Filho / Cuidador** | Gerencia família e assinatura, registra histórico, cria lembretes, coordena familiares e usa IA para decisões e relatórios. |
| **Idoso** | Recebe lembretes e mensagens, responde check-ins (ex.: bom / normal / ruim), envia mensagens curtas e usa o botão de ajuda. |
| **Familiares** | Acesso compartilhado: podem registrar informações e ver o histórico; não gerenciam assinatura. |

---

## Principais funcionalidades

- **Gestão:** conta, família, perfis dos idosos, convites e permissões.
- **Registros (texto-first):** consultas, sintomas, observações, decisões e notas rápidas.
- **Linha do tempo:** cronológica, com filtros por tipo, data e busca por texto.
- **Lembretes e agenda:** criar, editar, ver status (feito / pendente / adiado) e agenda consolidada.
- **Comunicação:** mensagens curtas filho ↔ idoso, check-ins e notificação imediata quando o idoso pede ajuda.
- **Coordenação:** histórico compartilhado, divisão de responsabilidades e comentários internos.
- **IA (GROQ):** sugestões de próximos passos, resumos, relatórios, organização de texto, apoio para consulta médica e alertas baseados em padrões.
- **Relatórios:** resumo médico automático, relatório mensal e exportação (PDF / texto).

O idoso tem **modo simples**: ver lembretes e agenda do dia, confirmar ou adiar, responder check-ins e enviar mensagem ou pedido de ajuda.

---

## Design e protótipo

- **Figma:** [Pais Amados — Protótipo e telas](https://www.figma.com/design/5gyCKqA1J22HacLhwDCdWd/Pais-Amados?node-id=0-1&t=S3POcnn44Su2JGo0-1)

---

## Visão geral do sistema

O diagrama abaixo mostra os atores (Filho principal, Filho apoio, Idosos — Pai/Mãe), a entidade **Familia** e as principais ações e funcionalidades ligadas a cada um.

![Diagrama UML do sistema](https://raw.githubusercontent.com/Pais-Amados/prototipo/refs/heads/main/uml.png)

---

## Privacidade e limites

**O app não tem:** rastreamento GPS, monitoramento 24/7, upload de documentos ou imagens pesadas, gravação automática de áudio ou vigilância passiva.

**O app tem:** foco em texto, comunicação manual, consentimento claro e controle pela família.

---

## Estrutura **pública** da organização

- **`firebase/`** — Definições e estrutura do banco.
- **`prototipo/`** — Layout (Inkscape) e diagrama UML (draw.io).
- **`app/`** — Aplicativo.
