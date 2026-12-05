# Guia de uso

O PROJECT OVERDRIVE foi pensado para acompanhar o desenvolvimento de um projeto ao longo do tempo — não apenas responder a uma solicitação isolada.

## 1. Instalação e ativação

O método exato depende da plataforma de IA utilizada:

- **Agentes compatíveis com skills:** instale ou adicione o arquivo `SKILL.md` como uma skill, seguindo o formato aceito pela plataforma.
- **Instruções de projeto:** copie o conteúdo de `SKILL.md` para o arquivo de instruções do projeto ou para as instruções personalizadas do agente.
- **Assistentes personalizados:** adicione as instruções à configuração do assistente, caso esse recurso esteja disponível.
- **Chat comum:** forneça o arquivo `SKILL.md` no início da sessão e disponibilize os arquivos e o contexto atual do projeto.

Não presuma que todas as plataformas reconhecem o mesmo formato ou carregam automaticamente os arquivos deste repositório. Confirme como a plataforma escolhida recebe instruções.

## 2. Quando utilizar

Ative o PROJECT OVERDRIVE para:

- Iniciar um projeto e definir sua estrutura.
- Assumir um projeto já existente.
- Investigar bugs e problemas difíceis de diagnosticar.
- Melhorar desempenho e consumo de recursos.
- Revisar arquitetura, código, design ou processos.
- Adicionar funcionalidades sem comprometer o que já existe.
- Preparar uma versão para lançamento.
- Verificar compatibilidade e estabilidade.
- Organizar projetos com muitas dependências e decisões.
- Transferir o trabalho para outro agente ou sessão de IA.

Para uma pergunta simples e isolada, não é necessário executar uma auditoria completa.

## 3. Primeiro uso: análise sem alterações

Depois de ativar a skill e fornecer os arquivos ou acessos necessários, utilize este prompt:

> Aplique o PROJECT OVERDRIVE a este projeto. Primeiro, inspecione todo o contexto que estiver realmente disponível e explique o objetivo, a estrutura, o estado atual, as restrições, as dependências e os principais riscos. Não altere nenhum arquivo nem execute ações destrutivas nesta etapa. Identifique as oportunidades de maior impacto e apresente um plano priorizado. Separe claramente fatos verificados, inferências e suposições.

Essa primeira etapa cria uma referência do estado atual antes de qualquer mudança.

## 4. Durante o desenvolvimento

Em cada tarefa relevante, informe o resultado desejado e as restrições importantes.

**Exemplo — otimização:**

> Melhore o tempo de inicialização sem alterar o comportamento visível para o usuário. Inspecione a implementação atual, identifique gargalos prováveis e proponha a menor mudança eficaz. Depois de implementar, execute as verificações disponíveis e informe exatamente o que mudou, quais testes foram executados e o que não pôde ser verificado.

**Exemplo — depuração:**

> Investigue a causa-raiz deste erro antes de sugerir uma correção. Analise os arquivos e logs disponíveis, diferencie fatos de hipóteses e não faça alterações até apresentar o diagnóstico e o plano.

**Exemplo — revisão crítica:**

> Revise esta solução com pensamento crítico. Procure premissas frágeis, problemas de arquitetura, riscos de compatibilidade e complexidade desnecessária. Não concorde automaticamente com minhas escolhas: justifique os problemas encontrados e recomende uma alternativa quando houver uma melhor.

**Exemplo — prevenção de regressões:**

> Quero adicionar esta funcionalidade sem quebrar o comportamento existente. Identifique os componentes afetados e suas dependências, implemente uma mudança focada e verifique os fluxos que podem sofrer regressões.

**Exemplo — atualização de contexto:**

> Atualize o registro do projeto com as decisões tomadas, alterações concluídas, testes e resultados, problemas conhecidos e próximos passos. Não inclua informações que não foram confirmadas.

Outras solicitações úteis:

- “Audite esta funcionalidade em busca de falhas e casos extremos.”
- “Encontre a causa do problema antes de propor uma solução.”
- “Identifique gargalos que possam ser medidos.”
- “Verifique se esta alteração é compatível com as versões utilizadas.”
- “Encontre uma solução mais simples sem perder os requisitos.”
- “Revise o projeto e atualize as prioridades.”

O agente deve ajustar a profundidade da análise ao risco e à complexidade da tarefa.

## 5. Antes de trocar de IA ou sessão

Solicite:

> Gere um PROJECT OVERDRIVE FIELD REPORT completo usando o modelo do repositório. O relatório deve ser autossuficiente e registrar o estado real do projeto, alterações exatas, decisões, ambiente, problemas conhecidos, testes e resultados, tarefas pendentes, alertas e as primeiras ações que o próximo agente deve executar. Não invente informações ausentes e marque o que não foi verificado.

Entregue o relatório e os arquivos relevantes ao próximo agente. O FIELD REPORT organiza o contexto, mas não substitui código-fonte, arquivos, logs ou evidências necessários para continuar o trabalho.

## 6. O que uma boa verificação deve informar

Ao concluir uma tarefa, o agente deve deixar claro:

- O que foi alterado.
- Por que a alteração foi feita.
- Quais arquivos ou componentes foram afetados.
- Quais testes ou verificações foram realmente executados.
- O resultado exato de cada verificação.
- O que não foi testado e por quê.
- Quais riscos ou tarefas de acompanhamento permanecem.

“Parece funcionar” não equivale a um teste aprovado. Se uma verificação não puder ser executada, isso deve ser informado.

## 7. Limitações práticas

O PROJECT OVERDRIVE não consegue:

- Aumentar a inteligência-base ou a janela de contexto do modelo.
- Conceder acesso a arquivos, aplicativos, redes, serviços ou ferramentas indisponíveis.
- Garantir que o código ou qualquer outro resultado esteja correto.
- Eliminar todos os bugs ou substituir testes e revisão humana.
- Ignorar políticas, permissões ou restrições da plataforma.
- Salvar o estado do projeto automaticamente quando a plataforma não oferece armazenamento persistente.

A finalidade é melhorar o processo de trabalho: compreensão, tomada de decisão, execução disciplinada, verificação e transferência de contexto.
