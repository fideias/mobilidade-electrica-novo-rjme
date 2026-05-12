# 🔌 Novo Regime Jurídico da Mobilidade Elétrica (RJME) — Análise para OPC

> Análise das alterações introduzidas pelo **Decreto-Lei n.º 93/2025** e pelo **Regulamento n.º 7/2026 da ERSE**, com foco no impacto para **Operadores de Pontos de Carregamento (OPC)**.

---

## 📋 Índice

- [Contexto](#contexto)
- [Principais Alterações](#principais-alterações)
- [Comparação: Regime Antigo vs. Novo](#comparação-regime-antigo-vs-novo)
- [Obrigações dos OPC](#obrigações-dos-opc)
- [Equipamento de Medição](#equipamento-de-medição)
- [Custos Estimados](#custos-estimados)
- [Isenções e Regime Transitório](#isenções-e-regime-transitório)
- [Prazos-Chave](#prazos-chave)
- [Portarias Complementares (Março 2026)](#portarias-complementares-março-2026)
- [Fontes Oficiais](#fontes-oficiais)

---

## Contexto

O novo RJME, estabelecido pelo **Decreto-Lei n.º 93/2025, de 14 de agosto**, alinhado com o **Regulamento (UE) 2023/1804 (AFIR)**, reformula profundamente o modelo da mobilidade elétrica em Portugal. O **Regulamento n.º 7/2026 da ERSE** (6 de janeiro) operacionaliza este novo enquadramento.

As mudanças mais significativas são:
- **Fim da centralização** através da MOBI.E como intermediário obrigatório
- **Eliminação da figura do CEME** (Comercializador de Eletricidade para a Mobilidade Elétrica)
- **Liberalização do serviço de carregamento**, passando os OPC a prestar o serviço diretamente
- **Criação dos PSME** (Prestadores de Serviços de Mobilidade Elétrica)

---

## Principais Alterações

| Área | Descrição |
|------|-----------|
| **Modelo de mercado** | Descentralizado — OPC prestam serviço diretamente, sem intermediação obrigatória da MOBI.E |
| **CEME** | Eliminados — podem converter-se em OPC ou PSME |
| **Pagamento ad hoc** | Obrigatório — qualquer utilizador pode carregar sem contrato prévio |
| **Meios de pagamento** | Cartão bancário, QR Code e outros meios eletrónicos amplamente usados |
| **Transparência de preços** | Preços e componentes visíveis antes do início do carregamento |
| **Taxas de ocupação** | Permitidas (overstay fee) com divulgação prévia |
| **Interoperabilidade** | Obrigatória entre diferentes redes de OPC |
| **Dados** | Partilha obrigatória com a EADME (Entidade Agregadora de Dados) |
| **Âmbito** | Alargado a veículos pesados e embarcações |
| **Inovação** | Smart charging, V2G (vehicle-to-grid), autoconsumo |

---

## Comparação: Regime Antigo vs. Novo

| Aspeto | Regime Antigo | Novo RJME |
|--------|---------------|-----------|
| **Intermediação** | MOBI.E como plataforma central obrigatória | OPC opera diretamente; MOBI.E evolui para EADME |
| **Comercialização** | Via CEME (contrato obrigatório) | Diretamente pelo OPC ou via PSME; pagamento ad hoc |
| **Contrato prévio** | Obrigatório para o utilizador (UVE) | Não obrigatório — carregamento ad hoc garantido |
| **Pagamento** | Através do CEME | Cartão bancário/QR Code direto no ponto |
| **Medição** | Sem requisitos MID explícitos generalizados | Contadores certificados MID obrigatórios |
| **Inspeções** | Requisitos menos detalhados | Inspeção inicial obrigatória + periódica (5 em 5 anos) |
| **Transparência** | Limitada | Preços em tempo real, componentes discriminadas |
| **Suporte ao utilizador** | Variável | Atendimento telefónico obrigatório (sem registo prévio) |
| **Qualidade de serviço** | Sem reporte obrigatório à ERSE | Indicadores de qualidade reportados periodicamente |
| **Autoconsumo/V2G** | Não previsto especificamente | Explicitamente permitido e incentivado |

---

## Obrigações dos OPC

### Técnicas
- ✅ Contadores certificados **MID** (Measuring Instruments Directive) em todos os pontos públicos
- ✅ Inspeção inicial antes da entrada em operação
- ✅ Inspeções periódicas de **5 em 5 anos** por entidades inspetoras reconhecidas
- ✅ Interoperabilidade entre redes

### Comerciais
- ✅ Permitir **carregamento ad hoc** (sem contrato prévio)
- ✅ Aceitar **cartão bancário e QR Code** (obrigatório em postos ≥ 50 kW)
- ✅ **Transparência de preços** — informação clara antes do carregamento
- ✅ Princípio da **não discriminação**

### Serviço e Qualidade
- ✅ **Atendimento telefónico** sem necessidade de registo prévio
- ✅ Reporte periódico de **indicadores de qualidade** à ERSE
- ✅ Divulgação de informação em **plataformas digitais** acessíveis

### Dados
- ✅ Fornecimento de dados (estáticos e dinâmicos) à **EADME**
- ✅ Conformidade com o **ponto de acesso nacional** (regulamento AFIR)

---

## Equipamento de Medição

### É necessário novo equipamento?

**✅ Sim.** O novo regime exige **contadores certificados MID** em todos os pontos de carregamento públicos para garantir precisão legal na faturação.

Se os carregadores atuais **não integram medição certificada MID**, será obrigatório:
- Adicionar contador MID externo, ou
- Substituir/retrofit do equipamento existente

### Quem fornece e paga?

| Equipamento | Responsável | Custo |
|-------------|-------------|-------|
| **Contador bidirecional** (rede E-REDES) | E-REDES | Gratuito |
| **Contador MID** (ponto de carregamento) | OPC / proprietário | A cargo do OPC |
| **Instalação** | OPC / proprietário | A cargo do OPC |
| **Comunicações (modem/SIM)** | OPC / proprietário | A cargo do OPC |

---

## Custos Estimados

### Contador MID e Componentes

| Item | Custo Estimado |
|------|----------------|
| **Contador MID** (unitário) | 50 € – 500 € |
| **Instalação** | 100 € – 300 € |
| **Modem + Cartão SIM M2M** (telemetria) | 20 € – 60 € / ano |
| **Retrofit MID em carregadores antigos** | 200 € – 500 € / ponto |
| **Solução all-in-one** (wallbox + contador MID integrado) | 300 € – 1.000 € |

### Carregamento (referência 2026)

| Tipo | Custo por kWh |
|------|---------------|
| **Privado (tarifa doméstica)** | 0,10 € – 0,21 € |
| **Rede pública (normal)** | 0,25 € – 0,50 € |
| **Rede pública (rápido)** | Até 0,60 €+ |

> ⚠️ Os custos variam conforme marca, especificações técnicas, potência e complexidade da instalação.

---

## Isenções e Regime Transitório

### Existem isenções para OPC atuais?

⚠️ **Não há isenção permanente.** O que existe:

- **Período transitório até 31/12/2026** — OPC podem optar por permanecer ligados à plataforma central ou operar sob o novo modelo
- **CEME** podem converter-se em OPC ou PSME durante o período transitório
- **Pontos de carregamento privados/acesso restrito** — regras diferenciadas e menos exigentes
- **Comunicação prévia vs. licença** — futura portaria poderá definir situações com regime simplificado

### Obrigações diferidas

| Obrigação | Quando se torna obrigatória |
|-----------|-----------------------------|
| Pagamento por cartão bancário em postos ≥ 50 kW já instalados | **1 de janeiro de 2027** |
| Todas as obrigações do novo regime | **1 de janeiro de 2027** |
| Regime transitório termina | **31 de dezembro de 2026** |

---

## Prazos-Chave

| Data | Evento |
|------|--------|
| **14 agosto 2025** | Publicação do Decreto-Lei n.º 93/2025 (novo RJME) |
| **Out-Nov 2025** | Consulta Pública CP 135 da ERSE (43 contributos recebidos) |
| **22 dezembro 2025** | ERSE aprova nova regulamentação da mobilidade elétrica |
| **6 janeiro 2026** | Publicação do Regulamento n.º 7/2026 da ERSE (RME) |
| **12 janeiro 2026** | Portaria n.º 16/2026/1 — Requisitos licença/comunicação prévia OPC |
| **23 janeiro 2026** | Portaria n.º 31/2026/1 — Dados dos carregadores à EADME |
| **19 março 2026** | Portaria n.º 118/2026/1 — Seguro obrigatório RC dos OPC |
| **26 março 2026** | Portaria n.º 128/2026/1 — Potências mínimas e regras técnicas |
| **27 março 2026** | Portaria n.º 130/2026/1 — Licenças utilização privativa |
| **31 dezembro 2026** | Fim do período transitório |
| **1 janeiro 2027** | Entrada em vigor plena de todas as obrigações |

---

## Consulta Pública CP 135 — Parecer ERSE

O parecer do Conselho Consultivo da ERSE (Secção do Setor Elétrico) sobre a CP 135 consolidou as seguintes orientações:

- **43 contributos** recebidos de diversas entidades do setor
- **Simplificação e redução de obrigações** — objetivo de facilitar a transição para o novo modelo
- **Coexistência de modelos** durante o período transitório (Mobi.E antigo + novo regime liberalizado)
- **Preservação de investimentos existentes** — regras do regime anterior mantidas até final de 2026
- **Alinhamento com AFIR** — interoperabilidade europeia como princípio orientador
- **Segundo contador dedicado** — possibilidade de contador dedicado à mobilidade elétrica em casa, empresas ou condomínios

> 📄 [Parecer CP 135 — ERSE (PDF)](https://www.erse.pt/media/b1dh11nu/parecer-cp-135-regulamenta%C3%A7%C3%A3o-mobilidade-el%C3%A9trica.pdf)

---

## Portarias Complementares (Janeiro–Março 2026)

| Portaria | Data | Âmbito |
|----------|------|--------|
| **n.º 16/2026/1** | 12 Jan | Requisitos para licença ou comunicação prévia do OPC |
| **n.º 31/2026/1** | 23 Jan | Normas de disponibilização e transmissão de dados à EADME |
| **n.º 118/2026/1** | 19 Mar | Seguro obrigatório de responsabilidade civil — valores mínimos anuais |
| **n.º 128/2026/1** | 26 Mar | Potências mínimas e regras técnicas para instalação e funcionamento |
| **n.º 130/2026/1** | 27 Mar | Licenças de utilização privativa de infraestrutura de carregamento |

---

## Metas AFIR (Regulamento UE 2023/1804)

| Meta | Requisito |
|------|-----------|
| **RTE-T (2025+)** | Potência mínima 400 kW + pelo menos 1 ponto de 150 kW a cada 60 km |
| **Cobertura territorial** | Progressivamente em toda a rede transeuropeia |
| **Interoperabilidade** | Obrigatória entre diferentes redes e países |
| **Veículos pesados** | Abrangidos com infraestrutura dedicada |
| **Embarcações** | Incluídas no âmbito da mobilidade elétrica |

---

## Fontes Oficiais

### Legislação Principal
- 📄 [Decreto-Lei n.º 93/2025 — Diário da República](https://diariodarepublica.pt/dr/detalhe/decreto-lei/93-2025)
- 📄 [Regulamento n.º 7/2026 da ERSE — Diário da República](https://diariodarepublica.pt/dr/detalhe/regulamento/7-2026-994000576)
- 📄 [Parecer CP 135 — Regulamentação Mobilidade Elétrica (ERSE)](https://www.erse.pt/media/b1dh11nu/parecer-cp-135-regulamenta%C3%A7%C3%A3o-mobilidade-el%C3%A9trica.pdf)
- 🇪🇺 [Regulamento (UE) 2023/1804 — AFIR](https://eur-lex.europa.eu/eli/reg/2023/1804/oj)

### Portarias 2026
- 📄 Portaria n.º 16/2026/1 (12 Jan) — Licença/comunicação prévia OPC
- 📄 Portaria n.º 31/2026/1 (23 Jan) — Dados à EADME
- 📄 Portaria n.º 118/2026/1 (19 Mar) — Seguro RC obrigatório
- 📄 Portaria n.º 128/2026/1 (26 Mar) — Potências mínimas e regras técnicas
- 📄 Portaria n.º 130/2026/1 (27 Mar) — Licenças utilização privativa

### Reguladores e Operadores
- 🌐 [ERSE — Entidade Reguladora dos Serviços Energéticos](https://www.erse.pt)
- 🌐 [E-REDES — Equipamentos de Contagem](https://www.e-redes.pt/pt-pt/equipamentos-de-contagem-0)
- 🌐 [DGEG — FAQ Mobilidade Elétrica](https://www.dgeg.gov.pt/pt/areas-setoriais/energia/energia-eletrica/mobilidade-eletrica/perguntas-frequentes-faq-s/)
- 🌐 [DGEG — Legislação Aplicável e Despachos](https://www.dgeg.gov.pt/pt/areas-setoriais/energia/energia-eletrica/mobilidade-eletrica/legislacao-aplicavel-e-despachos-dgeg/)
- 🌐 [MOBI.E — Legislação e Regulamentação](https://www.mobie.pt/mobilidade/legislacao-e-regulamentacao)

### Associações e Repositórios de Legislação
- 🚗 [UVE — Legislação Mobilidade Sustentável](https://www.uve.pt/page/legislacao/)
- 🚗 [APVE — Novo RJME](https://apve.pt/2025/08/18/novo-regime-juridico-da-mobilidade-eletrica-rjme/)
- 🏗️ [OERN — Decreto-Lei 93/2025](https://www.oern.pt/legislacao/decreto-lei-n-o-93-2025/)

### Análises Jurídicas
- 📑 [VdA — Nova Regulamentação do Setor](https://www.vda.pt/pt/publicacoes/insights/nova-regulamentacao-do-setor-da-mobilidade-eletrica/28239/)
- 📑 [Morais Leitão — Novo RJME](https://www.mlgts.pt/pt/conhecimento/publicacoes/Novo-Regime-Juridico-da-Mobilidade-Eletrica-RJME/26332/)
- 📑 [Abreu Advogados — Liberalização do Modelo](https://abreuadvogados.com/conhecimento/publicacoes/novo-regime-juridico-da-mobilidade-eletrica-liberalizacao-do-modelo-reforco-da-transparencia-e-novos-prazos-de-adaptacao/)
- 📑 [Cuatrecasas — Regulamentação Mobilidade Elétrica](https://www.cuatrecasas.com/pt/portugal/energia-infraestrutura/art/regulamentacao-mobilidade-eletrica)
- 📑 [Cuatrecasas — Guia Novo RJME](https://www.cuatrecasas.com/pt/portugal/energia-infraestrutura/art/guia-novo-regime-juridico-mobilidade-eletrica)
- 📑 [PwC — Novo Regime Jurídico](https://www.pwc.pt/pt/servicos/legal/legal-flash/novo-regime-juridico-mobilidade-eletrica.html)
- 📑 [IEP — Implicações para Inspeções](https://www.iep.pt/decreto-lei-n-o-93-2025-novo-regime-juridico-da-mobilidade-eletrica-e-implicacoes-para-as-inspecoes-de-carregadores-eletricos/)
- 📑 [UVE — Melhorias e Desafios](https://www.uve.pt/page/blueauto-09-2025/)
- 📰 [ECO — ERSE aprova nova regulamentação](https://eco.sapo.pt/2025/12/22/erse-aprova-nova-regulamentacao-da-mobilidade-eletrica/)
- 📰 [O Instalador — ERSE aprova regulamentação](https://www.oinstalador.com/Artigos/618164-ERSE-aprova-a-nova-regulamentacao-do-setor-da-Mobilidade-Eletrica.html)

### Custos e Equipamento
- 💰 [Free2move eSolutions — Contador MID](https://www.esolutions.free2move.com/eu/pt_pt/carregamento-de-carros-electricos-para-empresas/contador-mid/)
- 💰 [MOBI.E — Custo do Carregamento](https://www.mobie.pt/carregarveiculo/custodocarregamento)
- 💰 [Luz e Gás — Simulador de Carregamento](https://luzegas.pt/mobilidade-eletrica/carregamento/custo)

---

## ⚡ Recomendações Práticas para OPC

1. **Auditar equipamento atual** — verificar se os carregadores têm medição MID certificada
2. **Orçamentar upgrade/retrofit** — contadores MID + comunicações (~150€–800€/ponto)
3. **Planear inspeção inicial** — contratar entidade inspetora reconhecida
4. **Implementar pagamento ad hoc** — integrar terminal de pagamento ou QR Code
5. **Preparar reporte de qualidade** — sistemas para registar e reportar indicadores à ERSE
6. **Acompanhar portarias** — seguros, taxas e licenças (publicadas março 2026)
7. **Deadline: 31/12/2026** — todas as adaptações concluídas antes desta data

---

*Documento atualizado em maio de 2026. Informação sujeita a atualizações regulamentares.*
