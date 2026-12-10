# NotPaper Gestor 4.1 · Patrocínio (MG)

Cópia independente do Gestor (`gestor-v3/`) preparada para a apresentação em Patrocínio-MG.
A linha principal (`gestor-v3/`) não foi alterada.

## O que é real, estimado e simulado

Na tela, tudo o que não tem fonte oficial leva o selo cinza **simulado** (ou **estimado**) ao lado.

**Real e público**
- Prefeito: Gustavo Tambelini Brasileiro (signatário da Lei Complementar 281/2026).
- Estrutura de secretarias: site oficial da Prefeitura (Contato · Unidades Municipais) e LC 281/2026 (SEMDES).
- 82 unidades municipais com o endereço publicado pela Prefeitura.
- População: 89.826 habitantes (IBGE, Censo 2022).
- Ruas, quadras e córregos: OpenStreetMap, via Overture Maps (release 2026-11-18). Posição das unidades: CNEFE/IBGE.
- Orçamento 2026 (SICONFI/Tesouro Nacional, Prefeitura de Patrocínio, IBGE 3148103):
  - LOA R$ 840,4 mi; dotação atualizada, empenhado e liquidado por função até outubro: RREO do 5º bimestre/2026, Anexo 2.
  - Receita prevista e arrecadada por grupo: RREO, Anexo 1. IPTU, ISS, ITBI e IRRF mês a mês: RREO, Anexo 3.
  - RCL de 12 meses: R$ 754,7 mi até out/2026 (RREO, Anexo 3) e R$ 751,3 mi até ago/2026 (RGF).
  - Despesa com pessoal do Executivo: R$ 305,7 mi = 40,69% da RCL (RGF do 2º quadrimestre/2026).
  - Dívida consolidada R$ 74,0 mi; dívida consolidada líquida −R$ 10,2 mi (RGF do 2º quadrimestre/2026).
- 12 publicações reais da Prefeitura no PNCP (consulta em 09/12/2026), na tela de Licitações.
- Totais das filas de ressonância (1.459), densitometria (573) e tomografia (200): levantamento de set/2026.

**Estimado**
- Divisão das funções Administração (entre 6 secretarias) e Urbanismo (entre Obras e Urbanismo).
- Despesa com pessoal por secretaria (o total é real).
- Previsão por imposto e por mês (o RREO só publica a previsão por grupo e no ano).
- Limites de bairro (não são os oficiais).

**Simulado**
- Valor pago e liquidado a pagar (o RREO não traz pago por função).
- Percentuais de saúde, educação e FUNDEB (os anexos 8 e 12 do RREO 2026 ainda não estavam no SICONFI em 09/12/2026).
- Percentual de suplementação autorizado na LOA (20%), composição da dívida por contrato.
- Licitações e contratos da tabela principal, fornecedores, obras, pedidos de zeladoria, indicadores das unidades e a distribuição das filas por tempo de espera.

Achado para conferir: no RREO do 5º bimestre/2026, a dotação atualizada total é R$ 947,9 mi no Anexo 2 e R$ 848,8 mi no Anexo 1.
O Gestor usa o Anexo 2, cuja soma por função fecha com o total.

## IA
A pergunta livre e a conversa contínua funcionam na versão publicada no claude.ai (capacidade `sample`).
Fora do claude.ai (por exemplo, no GitHub Pages) a página usa o plano B: responde pelas perguntas planejadas, sem IA livre.
As 5 primeiras perguntas prontas do Prefeito são as do roteiro de demonstração (arrecadação até outubro, impostos mês a mês, pessoal e LRF, aplicação em saúde, UBS por bairro). As respostas vêm embutidas, com os números do SICONFI e o selo de simulado onde couber, e funcionam sem IA. Quem já tinha lista salva recebe as 5 uma única vez, no topo.

**UBS (conferido em 09/12/2026):** 19 UBS no mapa. 17 são fixas e estão no CNES como Unidade Básica de Saúde (fonte: espelho público do CNES em cebes.com.br), e 2 são itinerantes listadas no site da Prefeitura (Salitre de Minas e São Benedito). Quatro UBS do CNES faltavam no cadastro inicial e foram incluídas com o endereço do CNES e posição aproximada no centro do bairro: Dr. Walter Pereira Nunes (Nações, CNES 8202524), Jardim Sul (2901927), Dr. Carlos Cesar de Faria (Congonhas, 8243212) e CIAS Dr. José Figueiredo (Serra Negra, 2196409). O CNES lista ainda a Penitenciária e o CIAAP como unidade básica; não são UBS da rede municipal e ficaram de fora.

Uma resposta livre pode ser guardada com **☆ Salvar nas perguntas prontas**: ela abre na hora, mesmo sem IA, e entra no lugar de um erro da IA.
Toda resposta tem **Despachar a partir desta resposta** e, com voz ligada, **Ouvir** e **Parar**.

## Verificação
- `verificarFechamento()` no console: 6.817 verificações, 0 erros.
- Bateria automatizada (`/mnt/project-files/gestor-patrocinio-4.1/test3.js`): 269 testes, 0 falhas (18 perfis × 11 telas, 1.253 cliques, números contra a fonte oficial, 482 perguntas prontas sem IA, salvar e excluir pergunta, despacho pela IA, narração, botão Voltar).
- Telas em Chromium a 1366×768 e 1920×1080: sem erro no console e sem rolagem horizontal.
