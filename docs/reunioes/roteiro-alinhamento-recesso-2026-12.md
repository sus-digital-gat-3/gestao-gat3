# Roteiro de Reunião — Alinhamento GAT 3, Fechamento 2º Relatório e Recesso Acadêmico

- **Grupo:** GAT 3 — PET-Saúde Digital (UFRB / IFBA — SMS/SAJ: VISA e VIEP)
- **Referência temporal:** Dezembro/2026 (fechamento do 2º Relatório de Monitoramento até `31/12/2026` + planejamento do Recesso Acadêmico `Jan–Fev/2027`)
- **Painel de acompanhamento:** [GitHub Project #1 — Acompanhamento GAT 3](https://github.com/orgs/sus-digital-gat-3/projects/1) · [Plano de Trabalho](https://github.com/sus-digital-gat-3/gestao-gat3/blob/main/docs/plano-de-trabalho-gat3.md)
- **Duração sugerida:** 60 a 90 minutos

---

## Objetivos da Reunião
1. Esclarecer **9 pendências de status e escopo** identificadas no cruzamento entre os diários de campo dos discentes (ago/2025–dez/2026), a planilha oficial do projeto e os painéis (GitHub / Linear).
2. Fechar o balanço das entregas concluídas para o **2º Relatório de Monitoramento (`31/12/2026`)**.
3. Pactuar o **plano de atividades remotas para o recesso acadêmico** com responsáveis e prazos claros.
4. Definir a **ferramenta oficial única de gestão** do grupo para 2027 e regularizar os diários de campo.

---

## Bloco 1 — Esclarecimentos de Status e Escopo (30 min)

> *As atividades abaixo ficaram em aberto porque há informações complementares ou divergentes entre os diários dos estudantes. Cada item precisa de uma decisão rápida ("Sim/Não/Responsável").*

### 1. Novo formulário digital da VIEP (out/2026 — diário de Juliana)
- **Contexto:** O diário de outubro/2026 cita a criação e finalização de um *"novo formulário sob demanda da VIEP"*, sem nomear o agravo/tema.
- **Pergunta à equipe:** Trata-se de um formulário distinto do PNS (se sim, qual tema/link?) ou refere-se à 2ª rodada de ajustes do próprio formulário do PNS?
- **Decisão:** `[ ] Criar nova issue` · `[ ] Associar à issue #29 (PNS)`

### 2. Boletim Epidemiológico da VIEP × Boletim de Produção da VISA
- **Contexto:**
  - **VIEP:** Juliana iniciou o modelo do *1º Boletim Epidemiológico de SAJ* (SE 01–36/2025) em set/2025, Emilly tabulou SINAN 2021 em out/2025, e o tema voltou em reunião de 13/04/2026.
  - **VISA (`#17`, `#19`–`#22`, `#24`):** Análises descritivas de 2025 (Cadastros, Inspeções, Alvarás, Denúncias) concluídas em 15/04/2026; Cleyvison relatou finalização do boletim em maio/2026 para publicação no site da Prefeitura.
- **Perguntas à equipe:**
  1. O **Boletim Epidemiológico da VIEP** continua como produto próprio no escopo do GAT 3 ou foi suspenso/absorvido?
  2. O **Boletim da VISA (`#24`)** contempla apenas 2025? Já foi validado pela preceptoria/SMS e publicado no site da Prefeitura (podemos encerrar `#17`, `#19`–`#24` como `Concluído` no 2º Relatório)?
- **Decisão:** `[ ] Criar issue Boletim VIEP` · `[ ] Encerrar Boletim VISA no 2º Rel.` · `[ ] Manter em validação`

### 3. Vídeos Tutoriais e Tutorial Escrito do Novo Sistema VISA (`#53` e `#54`)
- **Contexto:** Kauã registrou a finalização do vídeo tutorial em nov/2026; Juliana relatou em 01/12/2026 que a versão computador está gravada e faltavam versão celular/tablet e vídeos seguintes (Responsável Técnico e Alvará); Alana relatou 2 vídeos (notebook + celular) entre 21/10 e 09/12/2026. Sobre o **tutorial escrito (`#53`)**, já existe o roteiro completo passo a passo feito por Juliana.
- **Perguntas à equipe:**
  1. O 1º vídeo tutorial (primeiro cadastro) já está finalizado e pronto para publicação no sistema VISA?
  2. Os vídeos adicionais (celular, RT e Alvará) serão etapas dentro de `#54` ou novas issues?
  3. Quem assume transformar o roteiro da Juliana no **Tutorial Escrito (`#53`)** durante o recesso?
- **Decisão:** _______________________________________________

### 4. Programa de Notificação Semanal — PNS (`#29`, `#31`, `#32`)
- **Contexto:** Após correções no formulário e regravação do 2º vídeo entre IFBA e UFRB, o pacote completo foi entregue em **05/10/2026**, ficando aguardando devolutiva da preceptora Jamila.
- **Pergunta à equipe:** A preceptora Jamila já validou o pacote final? Já há data para envio às 52 unidades e início do **monitoramento de adesão (`#32`)**?
- **Decisão:** _______________________________________________

### 5. Decisão Estratégica — Dashboards (`#40`, `#42`) e Capacitação em Power BI (`#57`)
- **Contexto:** Testes em abr–mai/2026 (Juliana, Cleyvison e Kauã) comprovaram que o **Power BI desktop é inviável nos PCs da VIEP** (hardware insuficiente + falta de suporte técnico pós-PET). Em out/2026 iniciou-se estudo de **VPS / assinatura em nuvem (`#66`)**.
- **Perguntas à equipe:**
  1. Qual arquitetura oficial adotar para os dashboards da VISA e VIEP em 2027: **(a)** ferramenta web leve (ex.: Looker Studio / painel web em VPS), **(b)** Power BI em nuvem custeado pela SMS, ou **(c)** painéis em Excel padronizado?
  2. O que fazer com a issue **`#57` — Elaborar plano de capacitação em Power BI**: manter, substituir pela nova ferramenta escolhida ou cancelar/focar em Excel + IA (`#49`, `#50`)?
- **Decisão:** _______________________________________________

### 6. Auditoria Comparativa SUVISA/DATASUS × SINAN (`#62`)
- **Contexto:** Planilhas comparativas de ~37 agravos (2021–2025) produzidas em out–nov/2025 (Alana, Kauã e Tauane), ficando pendente a coleta complementar no SINAN local (apenas 1 máquina) e a entrega do relatório técnico de discrepâncias.
- **Pergunta à equipe:** O relatório técnico de discrepâncias já foi entregue à VIEP ou será concluído na volta do recesso?
- **Decisão:** `[ ] Encerrar como Concluído` · `[ ] Finalizar relatório no 1º trim/2027`

### 7. Base Histórica da VISA (2021–2025) — Conferência Final e Consolidação (`#16`, `#18`)
- **Contexto:** Digitalização e padronização 2021–2025 concluídas, mas permanecem (a) checagem de pequenas divergências aritméticas na tabela de 2025 (`Tabela - VISA.docx`: soma de alvarás em DEZ e total "Existentes") e (b) unificação das planilhas anuais em **banco único consolidado (`#16`)**.
- **Pergunta à equipe:** Quem faz a conferência final e gera o arquivo único consolidado (2021–2025) durante o recesso?
- **Decisão:** Responsável: ___________________ · Prazo: ___/___/2027

### 8. Livro de Ações da VISA — Bizagi (`#27`) × Requisitos no Sistema VISA (`#63`)
- **Contexto:** 55 tipos de ações já catalogados (`#25`); especificação de requisitos do módulo Livro de Ações enviada para o sistema VISA (`#63`); em nov/2025 o Lab 08 do IFBA não tinha acesso ao Bizagi; fluxogramas de água, receituários e denúncias já concluídos (`#64`).
- **Perguntas à equipe:**
  1. Os 55 tipos do Livro de Ações já tiveram sua descrição completa finalizada (`#26`)?
  2. Os demais fluxos do Livro de Ações ainda serão modelados no **Bizagi (`#27`)** ou a entrega documental de requisitos/fluxogramas já atende a VISA?
  3. Quando agendar a validação dos fluxos concluídos com os profissionais da VISA (`#28`)?
- **Decisão:** _______________________________________________

### 9. Descentralização do SINAN (`#58`) + Regularização de Diários e Ferramenta Única
- **Perguntas à equipe:**
  1. **SINAN nas unidades (`#58`):** A reunião com o Núcleo Regional de Saúde (NRS) para avaliar o piloto nas USF São Francisco I e II já ocorreu ou será agendada para 2027?
  2. **Diários de campo:** Regularizar uploads na pasta compartilhada — **José** (pasta vazia), **Luiz Henrique** (último registro jul–ago/2026) e **Cleyvison** (último registro ago/2026).
  3. **Ferramenta oficial única para 2027:** Confirmar adoção definitiva do **GitHub Projects** (100% gratuito, campos da planilha + sub-issues) ou do **Linear**, encerrando a atualização paralela no ClickUp.
- **Decisão:** Ferramenta oficial: `[ ] GitHub Projects` · `[ ] Linear`

---

## Bloco 2 — Fechamento do 2º Relatório de Monitoramento (`31/12/2026`) (15 min)

Conferir rapidamente quais entregas da planilha passam de `0` para `1` em `Qtd. executada (2º Rel.)` até `31/12/2026`:

- [x] **Apresentação de socialização do GAT 3 (`#55`)** — 2ª rodada concluída em `01/12/2026` (UFRB).
- [ ] **Boletim de produção da VISA (`#24`)** — confirmar validação/publicação (Bloco 1, item 2).
- [ ] **Documento de descrição dos tipos de ações do Livro de Ações (`#26`)** — confirmar percentual concluído (Bloco 1, item 8).
- [ ] **Modelagem de processos da VISA (`#27` + `#64`)** — avaliar se os fluxogramas concluídos (água, receituários, denúncias, alvará) já contabilizam entrega parcial/total.
- [ ] **Incluir novas entregas comprovadas na planilha oficial** (ex.: *Web App/Campanha Tuberculose*, *Vídeos Tutoriais VISA*, *3 Resumos no Congresso da UFRB*, *Fluxogramas de Serviços VISA*).

---

## Bloco 3 — Definição de Atividades para o Recesso Acadêmico (`Jan–Fev/2027`) (25 min)

Sugestões de frentes **100% executáveis de forma remota/assíncrona** (seguindo o modelo de sucesso do recesso jan/2026):

| Frente no Recesso | Atividade sugerida | Issue(s) | Responsável(is) | Prazo |
| :--- | :--- | :---: | :--- | :---: |
| **1. Consolidação VISA** | Conferir inconsistências residuais 2025 e unificar planilhas 2021–2025 em banco único | `#16`, `#18` | *A definir* | `__/02/2027` |
| **2. Tutorial Escrito VISA** | Formatar o roteiro passo a passo (Juliana) em PDF/guia visual + FAQ | `#53` | *A definir* | `__/02/2027` |
| **3. Vídeos Tutoriais VISA** | Finalizar edição da versão celular/tablet e publicar os vídeos | `#54` | *A definir* | `__/02/2027` |
| **4. Planos de Capacitação** | Concluir planos de **Excel** e **Uso Responsável de IA** para servidores VISA/VIEP | `#49`, `#50` | *A definir* | `__/02/2027` |
| **5. Diretrizes LGPD** | Redigir cartilha/diretrizes de proteção de dados, anonimização e segurança de acesso | `#59` | *A definir* | `__/02/2027` |
| **6. Arquitetura BI / VPS** | Fechar parecer técnico sobre alternativa leve ao Power BI / VPS para dashboards | `#66` | *A definir* | `__/02/2027` |
| **7. Formação Discente** | Definir 1–2 cursos curtos remotos (ex.: LGPD na Saúde, Looker Studio/BI web ou GitHub) | *Nova* | Todos os discentes | `__/02/2027` |
| **8. Produção Científica** | Esboçar novos resumos/relato de experiência com resultados de 2025–2026 | `#70` | *A definir* | `__/02/2027` |

---

## Encaminhamentos Pós-Reunião
- [ ] Registrar as decisões desta reunião na ata em `docs/reunioes/`.
- [ ] Atualizar status, responsáveis (*Assignees*) e prazos no painel oficial (GitHub / Linear).
- [ ] Exportar/atualizar os números finais do **2º Relatório de Monitoramento (`31/12/2026`)** na planilha oficial do PET-Saúde Digital.
