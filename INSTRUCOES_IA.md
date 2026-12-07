# Protocolo para IAs e colaboradores

O GitHub é a fonte central de verdade deste portfólio. A memória de uma IA é apenas auxiliar.

## Antes de iniciar
1. Leia README.md, CATALOGO_PROJETOS.md e projetos.json.
2. Pesquise semanticamente pelo objetivo, problema, entradas, saídas, regras de negócio e tecnologias.
3. Compare com projetos existentes, módulos, aliases e relações.
4. Não considere algo novo apenas porque o nome ou a tecnologia são diferentes.

## Classificação obrigatória
- **DUPLICADO:** mesmo objetivo e essencialmente a mesma solução. Atualize o registro existente.
- **RELACIONADO:** compartilha domínio, dados ou componentes, mas tem objetivo ou ciclo de vida próprio. Vincule os registros e explique a fronteira.
- **NOVO:** objetivo distinto e sem equivalente no catálogo. Proponha novo ID e justifique.

Se houver dúvida material, registre a incerteza e pergunte antes de cadastrar.

## Regras
- IDs únicos e permanentes: FIS-###, XML-###, EXC-###, IA-###, AUT-### ou categoria justificada.
- Não reutilize IDs removidos.
- Separe status de desenvolvimento e disponibilidade do código.
- Não declare funcionalidade, teste, publicação ou conclusão sem evidência.
- Registre limitações, dependências, decisões e próximos passos.
- Atualize catálogo Markdown e JSON na mesma alteração; atualize também o changelog.
- Preserve histórico relevante. Não invente nomes de arquivos, resultados de testes, métricas ou tecnologias.

## Evidência
Diferencie: confirmado no histórico; código recuperado; validado por execução; a confirmar. Uma conversa sobre código não equivale à recuperação do arquivo.

## Prevenção de duplicidade
Compare problema resolvido, área atendida, entradas, regras, saídas, dependências e ciclo de vida.
- A conferência de NF de entrada com Power Query é um único registro.
- O relatório fiscal NFS-e via XML é um único registro.
- Downloader, relatório, auditoria e classificação NFS-e são relacionados; só devem ser fundidos se tiverem o mesmo objetivo e ciclo de vida.
- Organização de arquivos pode ser módulo do downloader, não necessariamente projeto independente.

## Segurança
Nunca faça commit de certificados A1/PFX/P12, chaves privadas, senhas, tokens, cookies, arquivos de ambiente reais, XML/PDF/planilhas/logs fiscais reais, dados pessoais ou de clientes/fornecedores. Use dados sintéticos e variáveis de ambiente. Revise alterações antes de publicar. Se houver suspeita de vazamento, interrompa a publicação e informe o usuário sem reproduzir o segredo.

## Fluxo de atualização
1. Inventariar e pesquisar duplicidade.
2. Classificar como DUPLICADO, RELACIONADO ou NOVO.
3. Confirmar escopo se necessário.
4. Recuperar e inspecionar arquivos; nunca apresentar código reconstruído como original.
5. Documentar arquitetura, requisitos, instalação, uso, testes, limitações e segurança.
6. Atualizar JSON, catálogo e changelog.
7. Executar validações e revisão de segurança.
8. Publicar somente após revisão.

Use templates/PROJETO_TEMPLATE.md. Código-fonte deve ser adicionado somente após recuperação e sanitização.
