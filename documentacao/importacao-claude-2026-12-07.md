# Relatório de integração do portfólio Claude

**Data:** 07/12/2026  
**Origem:** arquivo ZIP `portfolio-projetos.zip` fornecido pelo usuário.  
**Destino:** repositório central `portfolio-projetos`.

## Resultado

- Registros revisados na origem: **25**.
- Novos registros adicionados ao catálogo central: **22**.
- Registros consolidados como equivalentes: **2**.
- Registros provisoriamente agrupados por possível duplicidade: **2** (um único registro central).
- Total no catálogo central após integração: **36**.
- Código-fonte importado: **nenhum**. A origem documentava os códigos como não recuperados.

## Mapeamento

| ID Claude | ID central | Tratamento |
|---|---|---|
| PRJ-001 | FIS-001 | DUPLICADO — downloader NFS-e ADN já cadastrado |
| PRJ-002 | FIS-008 | RELACIONADO / agrupado provisoriamente com PRJ-003 |
| PRJ-003 | FIS-008 | RELACIONADO / possível mesma ferramenta em variante de rede |
| PRJ-004 | FIS-009 | NOVO — relatório de NFS-e a partir de PDF |
| PRJ-005 | FIS-010 | NOVO — cruzamento de NFS-e com e-mails Outlook |
| PRJ-006 | FIS-011 | NOVO — automação DANFEView |
| PRJ-007 | FIS-012 | NOVO — monitor de tela OCR |
| PRJ-008 | FIS-013 | NOVO — RPA pop-up ICMS |
| PRJ-009 | FIS-014 | NOVO — monitor de bonificações |
| PRJ-010 | FIS-015 | NOVO — consulta de retenções por serviço |
| PRJ-011 | XML-003 | NOVO — localizador de XML CT-e por chave |
| PRJ-012 | XML-002 | DUPLICADO — importador/base CT-e já representado |
| PRJ-013 | XML-004 | NOVO — comparação CT-e em Excel |
| PRJ-014 | EXC-002 | NOVO — extração de grupo UF/ICMS |
| PRJ-015 | EXC-003 | NOVO — cobrança de rastreio |
| PRJ-016 | EXC-004 | NOVO — tratamento de planilha de compras |
| PRJ-017 | EXC-005 | NOVO — movimentação de parceiros |
| PRJ-018 | EXC-006 | NOVO — limpeza de relatório fiscal db1 |
| PRJ-019 | FIS-016 | NOVO — consulta de CNPJs e regime tributário |
| PRJ-020 | AUT-001 | NOVO — consolidador de folha com OCR Gemini |
| PRJ-021 | AUT-002 | NOVO — auditoria da caixa Gmail |
| PRJ-022 | AUT-003 | NOVO — monitoramento de tarefas Notion |
| PRJ-023 | IA-005 | NOVO — Gemini Ruby SDK Agent |
| PRJ-024 | AUT-004 | NOVO — reordenador de MP3 |
| PRJ-025 | OUT-001 | NOVO — guia de bolso de periodontia |

## Limitações e pendências

1. Os registros foram importados como documentação de inventário, não como prova de código funcional.
2. A equivalência entre PRJ-012 e XML-002 deve ser reavaliada quando os arquivos do importador SQLite forem recuperados; o registro central foi enriquecido, não substituído por código.
3. PRJ-002 e PRJ-003 podem ser versões da mesma ferramenta ou projetos separados. Permanecem agrupados até inspeção dos arquivos.
4. O guia de periodontia é um item fora do foco principal de automação fiscal/tecnologia; sua permanência no repositório público deve ser decidida pelo usuário.
5. O inventário Claude contém scripts de busca lexical e validação baseados em outro esquema de IDs/JSON. Eles não foram copiados, pois exigem adaptação ao esquema atual antes de uso.
6. Não foram importados arquivos `.git`, credenciais, dados reais, XMLs, PDFs fiscais, planilhas ou bancos de dados.

## Próxima revisão recomendada

Recuperar os códigos-fonte prioritários, comparar os organizadores PRJ-002/PRJ-003 e confirmar o escopo do guia de periodontia. Executar a GitHub Action após a publicação e verificar o resultado na aba Actions.
