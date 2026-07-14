## Descrição

<!-- O que foi feito e por quê. Foque no contexto de negócio, não apenas no código.
     O reviewer não tem o mesmo contexto que você — ajude-o a entender a motivação. -->


## Motivação / Contexto

<!-- Por que essa mudança é necessária? Qual problema resolve?
     Se relevante, explique brevemente o cenário anterior vs. o novo comportamento. -->


## Issue relacionada

<!-- Referenciar a issue usando a sintaxe cross-repo.
     Isso cria o link cruzado automático no GitHub. -->

Resolve org/repo#___

## Tipo de mudança

<!-- Selecione um. Se mais de um se aplicar, escolha o predominante e mencione os demais na descrição. -->

- [ ] Feature (nova funcionalidade)
- [ ] Bugfix (correção não urgente)
- [ ] Hotfix (correção urgente em produção)
- [ ] Refatoração (sem mudança de comportamento)
- [ ] Documentação
- [ ] Infraestrutura / CI
- [ ] Outro: _________

## Escopo de impacto

- [ ] Apenas este repositório
- [ ] Requer mudança complementar em outro repo
  - [ ] PR complementar: <!-- cole o link do PR no outro repo -->

<!-- Essa seção evita merges parciais que quebram funcionalidade.
     Se a task envolve backend + frontend, ambos os PRs devem ser linkados aqui. -->

## Mudanças no banco de dados

<!-- Pule esta seção se o PR não altera o banco de dados. -->

- [ ] Script de migration incluído
- [ ] Mudança de schema é retrocompatível
- [ ] Afeta dados de produção (requer atenção extra no deploy)
- [ ] Foreign keys / constraints revisadas em todos os ambientes

<!-- Descreva os passos de migração de dados, intervenções manuais necessárias
     ou considerações sobre a ordem de deploy. -->


## Risco & Rollback

<!-- O que acontece se isso quebrar em produção? -->

**Nível de risco:** Baixo / Médio / Alto

**Plano de rollback:**
<!-- Isso pode ser revertido com um simples `git revert`?
     Requer reverter uma migration, restaurar dados ou alterar uma config?
     Se for um hotfix, descreva como desativar a mudança rapidamente (feature flag, toggle de config, etc.). -->


## Como testar

<!-- Passos objetivos para o reviewer validar a mudança.
     Seja específico: qual endpoint chamar, qual tela acessar, quais dados usar.
     Não escreva apenas "rodar os testes" — detalhe o cenário. -->

1.
2.
3.

## Screenshots / Evidências

<!-- Se aplicável: prints, GIFs, logs ou saída de terminal.
     Para mudanças visuais (frontend), screenshots são obrigatórios. -->


## Checklist do autor

- [ ] Fiz self-review do meu próprio código antes de solicitar revisão
- [ ] Código segue o padrão do projeto
- [ ] Testes foram adicionados ou atualizados
- [ ] Breaking changes documentadas (ou N/A)
- [ ] Commit messages seguem o padrão de mensagem de commit estabelecido pelo projeto
- [ ] Branch nomeada conforme padrão (`tipo/id-descricao`)
- [ ] Documentação atualizada (se necessário)
- [ ] Issue no GitHub Projects movida para "In Review"

## Observações para o reviewer

<!-- Pontos de atenção, trade-offs conscientes, dúvidas em aberto,
     ou débitos técnicos que ficaram para depois.
     Indique por onde o reviewer deveria começar a leitura, se houver
     um arquivo ou método principal. -->
