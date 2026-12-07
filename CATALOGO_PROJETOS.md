# Catálogo de Projetos

Inventário preliminar consolidado em 07/12/2026. Não representa confirmação de que os códigos-fonte estejam disponíveis neste repositório.

## Automação fiscal

### FIS-001 — Downloader de NFS-e pelo ADN
- **Desenvolvimento:** funcional em desenvolvimento.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** consultar e armazenar documentos NFS-e do Ambiente de Dados Nacional, com carga histórica e atualização incremental por NSU.
- **Escopo conhecido:** autenticação por certificado digital; comunicação HTTP; controle incremental de NSU; validação Base64/GZIP/XML; organização por data de emissão; deduplicação; tratamento de eventos; logs, tentativas automáticas e detecção de documentos retroativos.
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

### FIS-004 — Classificação da participação de uma empresa em NFS-e
- **Desenvolvimento:** em desenvolvimento.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** identificar a participação de cada parte no documento como tomadora, prestadora ou nenhuma das duas.
- **Limitação:** autonomia como projeto ainda incerta; pode ser módulo do ecossistema NFS-e.
- **Relacionados:** FIS-001, FIS-002, FIS-003.

### FIS-005 — Organização de documentos NFS-e por emissão
- **Desenvolvimento:** parcialmente implementado / escopo a confirmar.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** organizar documentos por unidade e data de emissão.
- **Limitação:** pode ser funcionalidade incorporada ao downloader; não contar como projeto independente sem confirmação.
- **Relacionado:** FIS-001.

### FIS-006 — Conferência de notas fiscais de entrada entre fontes
- **Desenvolvimento:** em desenvolvimento.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** comparar dados de um sistema de gestão com informações do Portal Nacional.
- **Tecnologia:** Excel e Power Query.
- **Regras discutidas:** chave de comparação com identificação fiscal e número da nota; tratamento de zeros à esquerda; preparação de planilha com linhas iniciais não tabulares.
- **Limitação:** arquivo e consulta não recuperados.

### FIS-007 — Diagnóstico de certificado digital no Windows
- **Desenvolvimento:** experimental / diagnóstico.
- **Código:** mencionado mas não recuperado.
- **Objetivo:** diagnosticar a configuração e a disponibilidade de certificado digital no Windows, sem expor material criptográfico.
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

## Projetos incorporados do inventário Claude

Foram incorporados 22 registros novos. Os detalhes abaixo refletem o inventário exportado, não uma recuperação ou validação dos códigos-fonte.

### FIS-008 — Organizador de PDFs de NFS-e
- Organiza PDFs em uma estrutura padronizada por período, unidade ou lote. O inventário Claude descreve uma variante em navegador (PRJ-002) e outra para diretórios compartilhados (PRJ-003); foram consolidadas provisoriamente por possível duplicidade. Código não recuperado.
- **Código-fonte:** não recuperado nesta importação.

### FIS-009 — Relatório de NFS-e a partir de PDFs
- Processa PDFs de diferentes origens documentais e gera relatórios de conferência em Excel. Relacionado ao relatório XML FIS-002, mas utiliza outra fonte de entrada.
- **Código-fonte:** não recuperado nesta importação.

### FIS-010 — Cruzamento de NFS-e com e-mails do Outlook
- Cruza números de NFS-e registrados em planilhas com mensagens exportadas do Outlook e gera relatórios formatados. Status não confirmado.
- **Código-fonte:** não recuperado nesta importação.

### FIS-011 — Automação de visualizador fiscal com PyAutoGUI e OCR
- Automatiza consultas repetitivas em uma interface de visualização de documentos fiscais usando reconhecimento de tela e OCR.
- **Código-fonte:** não recuperado nesta importação.

### FIS-012 — Monitor de tela com OCR para dados fiscais
- Monitora a tela e extrai campos fiscais para Excel/CSV. Status e código não confirmados.
- **Código-fonte:** não recuperado nesta importação.

### FIS-013 — RPA para confirmação de pop-ups de ICMS
- Automatiza interações com avisos de validação tributária em uma interface de documentos fiscais. Status e código não confirmados.
- **Código-fonte:** não recuperado nesta importação.

### FIS-014 — Monitor de informações comerciais
- Monitora informações comerciais em sistema web por automação de navegador. Parcialmente implementado segundo o inventário importado.
- **Código-fonte:** não recuperado nesta importação.

### FIS-015 — Consulta de retenções por código de serviço
- Consulta uma base JSON local de cadastros por código de serviço e exibe informações de retenção tributária.
- **Código-fonte:** não recuperado nesta importação.

### XML-003 — Localizador de XML de CT-e por chave de acesso
- Lê chaves em planilhas e localiza XMLs correspondentes dentro de ZIPs, inclusive com busca por CT-e complementar.
- **Código-fonte:** não recuperado nesta importação.

### XML-004 — Comparação de CT-e com planilhas de referência
- Compara resultados de consultas em uma interface de documentos fiscais com arquivos de referência logística.
- **Código-fonte:** não recuperado nesta importação.

### EXC-002 — Extração de grupo de UF em descrições de ICMS
- Macro VBA para identificar o grupo associado a uma UF em descrições de ICMS/ST e extrair os dados para novas colunas.
- **Código-fonte:** não recuperado nesta importação.

### EXC-003 — Automação de solicitações de atualização logística
- Macro VBA para enviar solicitações de atualização logística por e-mail, acionadas a partir de uma planilha Excel.
- **Código-fonte:** não recuperado nesta importação.

### EXC-004 — Tratamento de planilha de compras com Google Apps Script
- Automatiza o tratamento da aba ativa do Google Sheets usando dados de uma aba de referência.
- **Código-fonte:** não recuperado nesta importação.

### EXC-005 — Movimentação automática de registros entre planilhas
- Move registros entre abas de uma planilha quando um campo de identificação é preenchido, preservando dados e evitando duplicidade.
- **Código-fonte:** não recuperado nesta importação.

### EXC-006 — Macro VBA db1 para limpeza de relatório fiscal
- Ordena, formata e limpa dados de relatórios fiscais no Excel.
- **Código-fonte:** não recuperado nesta importação.

### FIS-016 — Consulta de CNPJs e regime tributário
- Consulta APIs públicas para obter razão social, situação cadastral e enquadramento tributário de CNPJs.
- **Código-fonte:** não recuperado nesta importação.

### AUT-001 — Consolidador de folha de pagamentos com OCR Gemini
- Aplicação HTML/JavaScript que consolida dados de PDFs de folha usando visão da API Gemini e validações cruzadas.
- **Código-fonte:** não recuperado nesta importação.

### AUT-002 — Auditoria recorrente da caixa de entrada do Gmail
- Classifica e-mails do Gmail por regras configuráveis e prepara resumos HTML automatizados via Make.
- **Código-fonte:** não recuperado nesta importação.

### AUT-003 — Monitoramento diário de tarefas fiscais no Notion
- Consulta registros de tarefas no Notion e envia resumos periódicos em HTML por e-mail via Make.
- **Código-fonte:** não recuperado nesta importação.

### IA-005 — Gemini Ruby SDK Agent v2.1
- Projeto planejado de SDK/agente Ruby para Gemini, com PRD, especificação RSpec e blueprint mencionados, ainda não recuperados.
- **Código-fonte:** não recuperado nesta importação.

### AUT-004 — Reordenador de arquivos e pastas MP3
- Script Python para renumerar arquivos e pastas MP3 com zeros à esquerda no Windows.
- **Código-fonte:** não recuperado nesta importação.

### Consolidações e equivalências identificadas
- Claude PRJ-001 foi identificado como equivalente ao FIS-001 (Downloader de NFS-e pelo ADN); informações consolidadas no registro existente.
- Claude PRJ-012 foi identificado como equivalente ao XML-002 (Base de dados de CT-e); informações consolidadas no registro existente.
- Claude PRJ-002 e PRJ-003 descrevem organizadores de PDFs de NFS-e com possível sobreposição. Foram reunidos provisoriamente em FIS-008, pendente de inspeção dos códigos.
- Os demais registros receberam IDs permanentes do catálogo central; os IDs PRJ-### do inventário Claude são mantidos apenas no relatório de migração.
