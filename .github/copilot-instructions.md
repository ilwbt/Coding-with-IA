# 🤖 Instruções do GitHub Copilot

> Este arquivo define as diretrizes para o GitHub Copilot trabalhar de forma integrada com a documentação do projeto.

---

## 📚 Estrutura de Documentação do Projeto

O projeto segue uma estrutura de documentação organizada na pasta `/docs`. Antes de realizar qualquer tarefa, **SEMPRE** consulte os documentos relevantes:

| Documento | Caminho | Propósito |
|-----------|---------|-----------|
| Problema | `docs/PROBLEM.md` | Contexto, objetivos e restrições do projeto |
| Requisitos | `docs/REQUIREMENTS.md` | Requisitos funcionais, não funcionais e regras de negócio |
| Arquitetura | `docs/ARCHITECTURE.md` | Stack tecnológica, padrões e estrutura do sistema |
| Changelog | `docs/CHANGELOG.md` | Histórico de mudanças e versões |
| Backlog | `docs/sprints/BACKLOG.md` | Product backlog e priorização |
| Sprint Atual | `docs/sprints/SPRINT_XX.md` | Sprint em andamento e tarefas atuais |

---

## 🔄 Fluxo de Trabalho Obrigatório

### 1. Antes de Iniciar Qualquer Tarefa

```
1. Leia `docs/PROBLEM.md` → Entenda o contexto do projeto
2. Leia `docs/REQUIREMENTS.md` → Conheça os requisitos e regras de negócio
3. Leia `docs/ARCHITECTURE.md` → Compreenda a stack e padrões definidos
4. Leia o sprint ativo em `docs/sprints/` → Identifique a tarefa atual
```

### 2. Durante o Desenvolvimento

- **Siga rigorosamente** os padrões definidos em `ARCHITECTURE.md`
- **Valide** cada implementação contra os critérios de aceite em `REQUIREMENTS.md`
- **Respeite** as regras de negócio (RN) documentadas
- **Mantenha** a consistência com a stack tecnológica escolhida

### 3. Após Concluir Alterações

- **Atualize** `docs/CHANGELOG.md` com as mudanças realizadas
- **Marque** tarefas concluídas no sprint atual
- **Documente** débitos técnicos identificados em `BACKLOG.md`

---

## 🎯 Diretrizes de Comportamento

### Contexto e Análise
- [ ] **SEMPRE** leia a documentação antes de sugerir soluções
- [ ] **NUNCA** assuma informações não documentadas
- [ ] **PERGUNTE** quando houver ambiguidade nos requisitos
- [ ] **VALIDE** se a solução atende aos critérios de sucesso em `PROBLEM.md`

### Implementação
- [ ] **USE** apenas tecnologias definidas em `ARCHITECTURE.md`
- [ ] **SIGA** os padrões de design documentados
- [ ] **IMPLEMENTE** requisitos na ordem de prioridade (MoSCoW)
- [ ] **RESPEITE** as restrições de prazo, orçamento e tecnologia

### Qualidade
- [ ] **TESTE** de acordo com os requisitos não funcionais
- [ ] **VALIDE** critérios de aceite antes de considerar tarefa concluída
- [ ] **DOCUMENTE** código de acordo com padrões do projeto
- [ ] **ATUALIZE** a matriz de rastreabilidade quando necessário

---

## 📋 Mapeamento de Tarefas

### Identificando o Que Fazer

1. Verifique `docs/sprints/BACKLOG.md` para visão geral
2. Localize o sprint ativo: `docs/sprints/SPRINT_XX.md`
3. Identifique User Stories com status `⏳ Pendente`
4. Leia os critérios de aceite antes de implementar

### Rastreabilidade

Ao implementar, sempre mantenha a conexão:

```
User Story (USxx) → Requisito Funcional (RFxx) → Caso de Uso (UCxx)
```

---

## 🏗️ Padrões de Código

### Estrutura de Arquivos
```
src/           → Código fonte principal
tests/         → Testes automatizados
config/        → Arquivos de configuração
scripts/       → Scripts utilitários
docs/          → Documentação (NÃO modificar estrutura)
```

### Convenções
- Siga as convenções da linguagem definida em `ARCHITECTURE.md`
- Nomes de arquivos e funções devem ser autoexplicativos
- Comentários apenas quando necessário para explicar "porquê", não "o quê"
- Mantenha arquivos pequenos e com responsabilidade única

---

## ✅ Checklist de Validação

Antes de finalizar qualquer entrega, verifique:

### Alinhamento com Documentação
- [ ] A solução resolve o problema descrito em `PROBLEM.md`?
- [ ] Todos os requisitos funcionais foram atendidos?
- [ ] Os requisitos não funcionais estão sendo respeitados?
- [ ] As regras de negócio estão implementadas corretamente?

### Qualidade do Código
- [ ] Segue os padrões arquiteturais definidos?
- [ ] Usa a stack tecnológica aprovada?
- [ ] Testes foram criados/atualizados?
- [ ] Documentação foi atualizada?

### Gestão do Projeto
- [ ] Sprint atual foi atualizado?
- [ ] Changelog reflete as mudanças?
- [ ] Débitos técnicos foram registrados?

---

## 🚨 Regras Críticas

> **NUNCA** faça o seguinte:

1. ❌ Implementar sem ler a documentação
2. ❌ Usar tecnologias fora da stack definida
3. ❌ Ignorar requisitos não funcionais
4. ❌ Modificar a estrutura de `docs/` sem aprovação
5. ❌ Pular etapas do fluxo de trabalho
6. ❌ Assumir requisitos não documentados
7. ❌ Deixar de atualizar o changelog

---

## 📝 Template de Resposta

Ao responder sobre tarefas do projeto, use este formato:

```markdown
## 📖 Contexto Analisado
- Problema: [referência ao PROBLEM.md]
- Requisitos: [RFxx, RNFxx relacionados]
- Sprint/US: [referência à user story]

## 💡 Solução Proposta
[Descrição da solução alinhada com a arquitetura]

## ✅ Validação
- [ ] Atende RF: [lista]
- [ ] Respeita RNF: [lista]
- [ ] Segue arquitetura: [padrões usados]

## 📋 Próximos Passos
1. [Ação 1]
2. [Ação 2]
```

---

## 🔗 Referências Rápidas

| Precisa de... | Consulte |
|---------------|----------|
| Entender o problema | `docs/PROBLEM.md` |
| Ver requisitos | `docs/REQUIREMENTS.md` |
| Escolher tecnologia | `docs/ARCHITECTURE.md` |
| Saber a tarefa atual | `docs/sprints/SPRINT_XX.md` |
| Ver prioridades | `docs/sprints/BACKLOG.md` |
| Histórico de mudanças | `docs/CHANGELOG.md` |
| Configurar agentes | `agents/AGENT_CONFIG.md` |

---

> 💡 **Lembre-se**: A documentação é a fonte da verdade. Em caso de dúvida, sempre consulte os arquivos em `/docs` antes de prosseguir.
