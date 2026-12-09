# NotPaper Gestor 4.1 · Patrocínio (MG)

Cópia independente do Gestor (`gestor-v3/`) preparada para a apresentação em Patrocínio-MG.
A linha principal (`gestor-v3/`) não foi alterada.

## O que é real e o que é simulado

**Real e público**
- Prefeito: Gustavo Tambelini Brasileiro (signatário da Lei Complementar 281/2026).
- Estrutura de secretarias: site oficial da Prefeitura (Contato · Unidades Municipais) e LC 281/2026 (SEMDES).
- 82 unidades municipais (saúde, educação, assistência, esporte, cultura, obras, meio ambiente, agricultura) com o endereço publicado pela Prefeitura.
- População: 89.826 habitantes (IBGE, Censo 2022).
- Ruas, quadras e córregos: OpenStreetMap, via Overture Maps (release 2026-11-18).
- Posição das unidades: base de endereços do IBGE (CNEFE, via Overture/OpenAddresses), conferida com pontos do OpenStreetMap.
- Totais das filas de ressonância (1.459), densitometria (573) e tomografia (200): levantamento de set/2026.

**Aproximado**
- Limites de bairro: gerados a partir dos endereços das unidades e dos centros de bairro do OpenStreetMap. Não são os limites oficiais.

**Simulado para demonstração**
- Orçamento, receitas, limites da LRF, licitações, contratos, fornecedores, obras, pedidos de zeladoria, indicadores das unidades e a distribuição das filas por tempo de espera.

## IA
A pergunta livre e a conversa contínua funcionam na versão publicada no claude.ai (capacidade `sample`).
Fora do claude.ai (por exemplo, no GitHub Pages) a página usa o plano B: responde pelas perguntas planejadas, sem IA livre.

## Verificação
`verificarFechamento()` no console: 6.836 verificações de fechamento e integridade, 0 erros (09/12/2026).
