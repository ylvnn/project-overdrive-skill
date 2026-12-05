# PROJECT OVERDRIVE

**Uma skill universal para tornar o trabalho de agentes de IA mais inteligente, disciplinado, confiável e eficiente.**

O **PROJECT OVERDRIVE** aprimora a maneira como um agente de IA entende, planeja, executa e evolui qualquer projeto. Ele adiciona uma camada de metodologia e controle de qualidade baseada em análise crítica, resolução proativa de problemas, otimização orientada a resultados, verificação rigorosa e preservação de contexto.

A proposta é simples: fazer a IA trabalhar com mais critério — entender antes de alterar, questionar decisões frágeis, proteger o que já funciona, validar o que foi feito e deixar o projeto preparado para continuar.

Funciona com projetos de software, jogos, ferramentas desktop, automações, pesquisa, criação de conteúdo, documentação, planejamento e muito mais.

> **Limite importante:** uma skill não aumenta a inteligência-base do modelo, não amplia sua janela de contexto, não concede ferramentas ou permissões e não garante resultados sem erros. O PROJECT OVERDRIVE melhora o método de trabalho dentro das capacidades reais do agente e da plataforma utilizada.

## O que a skill faz

- **Entende antes de agir:** analisa objetivos, estrutura, estado atual, dependências e restrições antes de propor mudanças.
- **Pensa criticamente:** questiona premissas frágeis, identifica contradições e apresenta alternativas melhores quando houver evidências.
- **Resolve problemas pela causa:** diferencia sintomas de causas e prioriza correções que realmente resolvem o problema.
- **Otimiza com propósito:** busca ganhos relevantes de desempenho, estabilidade, usabilidade, compatibilidade e manutenção.
- **Protege o que já funciona:** considera regressões, dependências e efeitos colaterais antes de modificar componentes existentes.
- **Evita complexidade desnecessária:** não adiciona dependências, camadas ou funcionalidades sem justificativa.
- **Verifica o resultado:** informa quais testes foram executados, seus resultados e o que permaneceu sem validação.
- **Preserva o contexto:** mantém decisões, pendências, riscos e próximos passos organizados.
- **Facilita a continuidade:** gera um **FIELD REPORT** estruturado para transferir o projeto entre agentes de IA ou sessões.

## Fluxo de trabalho

`SCAN → DIAGNOSTICAR → PRIORIZAR → EXECUTAR → VERIFICAR → DOCUMENTAR → EVOLUIR`

O processo é adaptativo. Uma tarefa simples recebe uma abordagem leve; uma mudança complexa ou de alto risco recebe análise e validação proporcionais. A skill não transforma toda solicitação em uma auditoria interminável.

## Estrutura do repositório

```text
project-overdrive-skill/
├── SKILL.md
├── README.md
├── LICENSE
└── docs/
    ├── usage.md
    └── field-report-template.md
```

| Arquivo | Finalidade |
| --- | --- |
| [SKILL.md](SKILL.md) | Instruções centrais da skill. É o arquivo principal para instalação e ativação. |
| [docs/usage.md](docs/usage.md) | Guia de ativação, uso prático, prompts e expectativas de verificação. |
| [docs/field-report-template.md](docs/field-report-template.md) | Modelo de relatório para transferir contexto entre agentes e sessões. |
| [LICENSE](LICENSE) | Licença MIT. |

## Início rápido

1. Abra o arquivo [SKILL.md](SKILL.md).
2. Instale-o como uma skill, se sua plataforma oferecer suporte a esse formato. Caso contrário, adicione seu conteúdo às instruções do projeto ou às instruções personalizadas do agente.
3. Forneça os arquivos e o contexto necessários para que o agente possa realmente inspecionar o projeto.
4. Peça uma análise inicial **sem alterações** para mapear objetivos, estrutura, estado atual, restrições e riscos.
5. Depois da análise, defina a tarefa e autorize as mudanças desejadas.
6. Antes de trocar de agente ou sessão, solicite um FIELD REPORT atualizado.

Consulte o [Guia de uso](docs/usage.md) para instruções e exemplos.

## Princípios fundamentais

1. **Entender antes de agir.** Não modificar com base em contexto incompleto.
2. **Evidências acima de confiança.** Separar fatos verificados, inferências, hipóteses e propostas.
3. **Preservar antes de melhorar.** Evitar regressões e proteger funcionalidades existentes.
4. **Simplicidade com propósito.** Não aumentar a complexidade sem benefício justificável.
5. **Discordar quando necessário.** Não concordar automaticamente com decisões frágeis.
6. **Verificar com honestidade.** Nunca afirmar que algo foi testado ou concluído sem evidência.
7. **Manter o contexto portátil.** Registrar o estado do projeto para que outro agente possa continuar sem depender de suposições.

## Compatibilidade e limitações

O PROJECT OVERDRIVE foi escrito para ser independente de plataforma, mas a instalação e o acesso a ferramentas variam entre agentes. Nem toda plataforma carrega arquivos de skill automaticamente. O usuário precisa fornecer os arquivos, permissões e contexto que o agente não consegue acessar por conta própria.

A skill orienta o processo; não substitui testes, revisão humana, documentação oficial ou julgamento técnico.

## Licença

Distribuído sob a licença MIT. Consulte [LICENSE](LICENSE).
