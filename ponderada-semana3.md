# Atividade — RNFs, Diagramas de Sequência e Rastreabilidade

**Projeto:** AgroFlow — BrPec Agropecuária S.A.

---

## 1. Tabela de RNFs — 8 eixos

| Eixo | Métrica / critério testável |
|---|---|
| **USAB** — Usabilidade | Capataz conclui registro de movimentação em até 3 min sem auxílio, validado em teste de guerrilha com 5 usuários reais; botões com área mínima de 44×44 px |
| **CONF** — Confiabilidade | 0 perdas em 100 ciclos automatizados de sincronização (Jest + simulação de queda de conexão durante envio) |
| **DES** — Desempenho | p95 < 3000 ms para GET de listas com 25 usuários simultâneos; operações offline com latência local < 200 ms |
| **SUP** — Suportabilidade | 100% das atualizações via deploy remoto (CI/CD); 0 deslocamentos a campo registrados em log mensal de manutenção |
| **SEG** — Segurança | 0 acessos indevidos em 50 testes de penetração com usuários de retiros distintos; tentativas inválidas geram HTTP 403 e ficam em log de auditoria |
| **CAP** — Capacidade | p95 < 3000 ms com 25 usuários simultâneos em teste de carga (k6 ou JMeter); banco comporta 100 mil movimentações sem reestruturação |
| **REST** — Restrições de design | 100% das telas aprovadas pelo parceiro em revisão de UI; nenhum app nativo no escopo |
| **ORG** — Organizacionais | 99,9% dos campos do template original presentes na exportação; arquivo abre corretamente em Excel 2016+ e LibreOffice 7+ |

---

## 2. Diagramas de Sequência (Controller → Service → Repository → Banco)

### 2.1 Diagrama 1 — Registrar movimentação bovina

```mermaid
sequenceDiagram
    actor Capataz
    participant Controller
    participant Service
    participant Repository
    participant Banco as Banco SQLite

    Note over Capataz,Banco: Fluxo Principal — registro válido
    Capataz->>Controller: POST /movimentacoes (dados, evidência, idCapataz)
    Controller->>Service: registrar(dados, idCapataz)
    Service->>Service: validarCampos()
    Service->>Service: validarGeoFoto()
    Service->>Repository: salvar(movimentacao)
    Repository->>Banco: INSERT INTO movimentacoes (status='pendente')
    Banco-->>Repository: id gerado
    Repository-->>Service: objeto persistido
    Service-->>Controller: { sucesso: true, status: 'pendente' }
    Controller-->>Capataz: 201 Created

    Note over Capataz,Banco: Fluxo Alternativo — tipo='morte' sem causa de óbito
    Capataz->>Controller: POST /movimentacoes (tipo='morte', sem causa)
    Controller->>Service: registrar(dados, idCapataz)
    Service->>Service: validarCampos() falha
    Service-->>Controller: throw ValidationError("causa do óbito obrigatória")
    Controller-->>Capataz: 400 Bad Request
```

---

### 2.2 Diagrama 2 — Validar registros do Capataz

```mermaid
sequenceDiagram
    actor Supervisor
    participant Controller
    participant Service
    participant Repository
    participant Banco as Banco SQLite

    Note over Supervisor,Banco: Fluxo Principal — aprovação
    Supervisor->>Controller: PATCH /movimentacoes/:id/aprovar
    Controller->>Service: aprovar(idMov, idSupervisor)
    Service->>Repository: buscarPorId(idMov)
    Repository->>Banco: SELECT * FROM movimentacoes WHERE id = ?
    Banco-->>Repository: registro
    Repository-->>Service: objeto Movimentacao
    Service->>Service: validarPerfilSupervisor()
    Service->>Repository: atualizar(status='aprovado', idValidador, timestamp)
    Repository->>Banco: UPDATE movimentacoes
    Banco-->>Repository: 1 linha afetada
    Repository-->>Service: sucesso
    Service-->>Controller: { aprovado: true }
    Controller-->>Supervisor: 200 OK

    Note over Supervisor,Banco: Fluxo Alternativo — rejeição com justificativa
    Supervisor->>Controller: PATCH /movimentacoes/:id/rejeitar (justificativa)
    Controller->>Service: rejeitar(idMov, idSupervisor, justificativa)
    Service->>Service: validarJustificativaPreenchida()
    Service->>Repository: atualizar(status='rejeitado', justificativa)
    Repository->>Banco: UPDATE movimentacoes
    Banco-->>Repository: 1 linha afetada
    Repository-->>Service: sucesso
    Service-->>Controller: { rejeitado: true }
    Controller-->>Supervisor: 200 OK
```

---

### 2.3 Diagrama 3 — Gerar relatório consolidado

```mermaid
sequenceDiagram
    actor Gerente
    participant Controller
    participant Service
    participant Repository
    participant Banco as Banco SQLite

    Note over Gerente,Banco: Fluxo Principal — relatório com dados aprovados
    Gerente->>Controller: GET /relatorios/movimentacoes?periodo=semanal
    Controller->>Service: gerarRelatorio(filtros, idGerente)
    Service->>Service: validarPerfilGerente()
    Service->>Repository: listarAprovadasPorPeriodo(filtros)
    Repository->>Banco: SELECT * WHERE status='aprovado' AND data BETWEEN ? AND ?
    Banco-->>Repository: lista de registros
    Repository-->>Service: array de movimentações
    Service->>Service: gerarPlanilhaXLSX(lista)
    Service-->>Controller: arquivo binário
    Controller-->>Gerente: 200 OK + download (.xlsx)

    Note over Gerente,Banco: Fluxo Alternativo — sem dados aprovados no período
    Gerente->>Controller: GET /relatorios/movimentacoes?periodo=semanal
    Controller->>Service: gerarRelatorio(filtros, idGerente)
    Service->>Repository: listarAprovadasPorPeriodo(filtros)
    Repository->>Banco: SELECT * WHERE status='aprovado' AND ...
    Banco-->>Repository: lista vazia
    Repository-->>Service: []
    Service-->>Controller: { aviso: 'sem dados aprovados' }
    Controller-->>Gerente: 204 No Content
```

---

## 3. Tabela de Rastreabilidade (RF → RNF → Diagrama)

| Diagrama | RFs cobertos | RNFs cobertos |
|---|---|---|
| Diagrama 1 — Registrar movimentação | RF001, RF003, RF004, RF005 | USAB, CONF, DES, SEG |
| Diagrama 2 — Validar registros | RF006 | SEG, USAB, CAP |
| Diagrama 3 — Gerar relatório | RF007 | ORG, DES, SEG, REST |