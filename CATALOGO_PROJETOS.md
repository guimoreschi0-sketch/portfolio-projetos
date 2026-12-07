# Catálogo de Projetos

Inventário preliminar consolidado em 07/12/2026. Não representa confirmação de que os códigos-fonte estejam disponíveis neste repositório.

## Automação fiscal

### FIS-001 — Downloader de NFS-e pelo ADN
- **Desenvolvimento:** funcional em desenvolvimento.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** consultar e armazenar documentos NFS-e do Ambiente de Dados Nacional, com carga histórica e atualização incremental por NSU.
- **Escopo conhecido:** certificado A1 no repositório do Windows; curl/Schannel; controle de NSU por filial; validação Base64/GZIP/XML; organização por data de emissão; deduplicação; tratamento de eventos; logs, retries e detecção de documentos retroativos.
- **Limitação:** código discutido em conversas não foi recuperado. Revalidar antes de publicar.
- **Relacionados:** FIS-002, FIS-003, FIS-004, FIS-005.

### FIS-002 — Relatório fiscal de NFS-e via XML
- **Desenvolvimento:** funcional em desenvolvimento.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** gerar relatório de conferência a partir de XMLs NFS-e locais.
- **Escopo:** seleção de período; data de emissão baseada em dhProc, separada da competência dCompet; associação de eventos; planilha com notas, eventos, resumo e pendências.
- **Limitação:** fonte e planilha de referência não recuperadas.
- **Relacionados:** FIS-001, FIS-003, FIS-004.

### FIS-003 — Auditoria de integridade de NFS-e
- **Desenvolvimento:** parcialmente implementado / em desenvolvimento.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** auditar divergências entre documentos do ADN e acervo local, sem alterar documentos.
- **Escopo:** rotina independente do downloader, comparação de documentos, lacunas, eventos e inconsistências, relatórios e possível execução em segundo plano.
- **Limitação:** independência real precisa ser verificada, pois foram discutidas dependências com funções do downloader.
- **Relacionados:** FIS-001, FIS-002.

### FIS-004 — Classificação do papel da DICOMP em NFS-e
- **Desenvolvimento:** em desenvolvimento.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** classificar documentos conforme participação da empresa como tomadora, prestadora ou nenhuma das duas.
- **Limitação:** autonomia como projeto ainda incerta; pode ser módulo do ecossistema NFS-e.
- **Relacionados:** FIS-001, FIS-002, FIS-003.

### FIS-005 — Organização de documentos NFS-e por emissão
- **Desenvolvimento:** parcialmente implementado / escopo a confirmar.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** organizar documentos por filial e data de emissão.
- **Limitação:** pode ser funcionalidade incorporada ao downloader; não contar como projeto independente sem confirmação.
- **Relacionado:** FIS-001.

### FIS-006 — Conferência de notas fiscais de entrada entre fontes
- **Desenvolvimento:** em desenvolvimento.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** comparar dados do sistema interno com informações do Portal Nacional.
- **Tecnologia:** Excel e Power Query.
- **Regras discutidas:** chave de comparação com identificação fiscal e número da nota; tratamento de zeros à esquerda; preparação de planilha com linhas iniciais não tabulares.
- **Limitação:** arquivo e consulta não recuperados.

### FIS-007 — Diagnóstico de certificado digital A1
- **Desenvolvimento:** experimental / diagnóstico.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** diagnosticar certificado no Windows, provedor, contêiner e presença de chave privada.
- **Limitação:** confirmar se é ferramenta reutilizável ou script pontual. Nunca armazenar material secreto.
- **Relacionado:** FIS-001.

## Dados e XML

### XML-001 — Base fiscal estruturada de XML
- **Desenvolvimento:** planejado.
- **Código:** não identificado.
- **Objetivo:** estruturar XMLs fiscais em base consultável, com organização e consultas semelhantes a SQL.
- **Limitação:** escopo documental, esquema, banco e consultas ainda indefinidos.

### XML-002 — Base de dados de CT-e
- **Desenvolvimento:** em desenvolvimento / preparação.
- **Código:** não identificado.
- **Objetivo:** base fiscal consultável a partir de arquivos ZIP contendo XMLs de CT-e.
- **Limitação:** código, esquema, ingestão e consultas não recuperados.
- **Relacionado:** XML-001.

## Excel e produtividade

### EXC-001 — Extração de dados fiscais de PDF para Excel
- **Desenvolvimento:** planejado.
- **Código:** não identificado.
- **Objetivo:** extrair número da nota, emissão, série, chave de acesso e valor de documentos PDF para planilha.
- **Limitação:** layouts, OCR e validações ainda precisam ser definidos.

## Inteligência artificial e agentes

### IA-001 — MUSE como assistente pessoal
- **Desenvolvimento:** em desenvolvimento / configuração.
- **Código:** não identificado.
- **Objetivo:** configurar o MUSE como assistente pessoal para memória, organização, pesquisa e tarefas cotidianas.
- **Limitação:** integrações discutidas não estão todas confirmadas como operacionais.

### IA-002 — Memória pessoal independente de IA
- **Desenvolvimento:** planejamento arquitetural.
- **Código:** não identificado.
- **Objetivo:** memória portátil acessível por diferentes IAs, independente de modelo/provedor e com custo zero ou mínimo.
- **Limitação:** armazenamento, sincronização, acesso e política de atualização ainda precisam ser definidos.
- **Relacionados:** IA-001, IA-003.

### IA-003 — Biblioteca de skills interoperáveis para agentes
- **Desenvolvimento:** pesquisa / experimental.
- **Código:** não identificado.
- **Objetivo:** identificar, adaptar e organizar skills reutilizáveis para agentes.
- **Limitação:** compatibilidade com MUSE e execução de skills externas não confirmadas.
- **Relacionados:** IA-001, IA-002.

### IA-004 — Integrações e automações com agentes de IA
- **Desenvolvimento:** pesquisa / planejado.
- **Código:** não identificado.
- **Objetivo:** explorar integrações entre modelos de IA, mensageria, planilhas e ferramentas de automação.
- **Tecnologias investigadas:** Gemini API, Telegram, Google Sheets, Make.com e WAHA.
- **Limitação:** pesquisa e planejamento não equivalem a implantação.
- **Relacionados:** IA-001, IA-003.

## Itens não cadastrados como projetos independentes
- Power Query de conferência e relatórios fiscais foram consolidados nos registros correspondentes.
- Organização de XMLs permanece como escopo associado até confirmação de autonomia.
- PyAutoGUI, DANFE View e ferramentas pesquisadas não foram classificados como projetos próprios concluídos.
- Simuladores tributários e macros VBA não foram identificados com evidência suficiente.
- Agentes e repositórios apenas pesquisados não são tratados como sistemas implementados.

## Próximas revisões
1. Recuperar fontes dos projetos NFS-e.
2. Confirmar se FIS-004 e FIS-005 são módulos de FIS-001.
3. Definir arquitetura de XML-001 e XML-002.
4. Atualizar estados somente após inspeção e teste dos arquivos.
