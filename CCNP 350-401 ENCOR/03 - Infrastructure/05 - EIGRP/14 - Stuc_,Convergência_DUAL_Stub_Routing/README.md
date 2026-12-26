# EIGRP — Stuck-in-Active (SIA), Convergência DUAL e Stub Routing (CCNP ENCOR 350-401)

- [EIGRP — Stuck-in-Active (SIA), Convergência DUAL e Stub Routing (CCNP ENCOR 350-401)](#eigrp--stuck-in-active-sia-convergência-dual-e-stub-routing-ccnp-encor-350-401)
  - [🎯 Objetivo e Contexto na Trilha CCNP ENCOR (350-401)](#-objetivo-e-contexto-na-trilha-ccnp-encor-350-401)
  - [1. Visão Geral: Escopo de Consulta (Query) e Convergência DUAL](#1-visão-geral-escopo-de-consulta-query-e-convergência-dual)
  - [2. Stuck-in-Active (SIA): Anatomia, Opcodes e Diagnóstico](#2-stuck-in-active-sia-anatomia-opcodes-e-diagnóstico)
    - [2.1. Temporizadores e Mecanismo SIA](#21-temporizadores-e-mecanismo-sia)
    - [2.2. Causas Comuns em Laboratório e Produção](#22-causas-comuns-em-laboratório-e-produção)
  - [3. EIGRP Stub Routing (Equivalente Funcional a "Áreas Stub" no EIGRP)](#3-eigrp-stub-routing-equivalente-funcional-a-áreas-stub-no-eigrp)
    - [3.1. Como o Stub Reduz o SIA](#31-como-o-stub-reduz-o-sia)
    - [3.2. Opções Principais de Stub (Named Mode)](#32-opções-principais-de-stub-named-mode)
  - [4. Boas Práticas de Validação (CLI e Wireshark)](#4-boas-práticas-de-validação-cli-e-wireshark)
  - [🧪 Pronto para Testar seu Conhecimento?](#-pronto-para-testar-seu-conhecimento)

## 🎯 Objetivo e Contexto na Trilha CCNP ENCOR (350-401)

Este documento reúne a base teórica de **convergência EIGRP, estados Active/SIA, mitigação com sumarização e EIGRP Stub Routing** (incluindo *Named Mode* / Dual-Stack), alinhado ao estilo dos módulos anteriores do repositório e pronto para servir de apoio ao laboratório prático seguinte.

---

## 1. Visão Geral: Escopo de Consulta (Query) e Convergência DUAL

No EIGRP, a convergência é governada pelo algoritmo **DUAL** (*Diffusing Update Algorithm*). Quando um roteador perde o *Successor* de um prefixo e **não possui um *Feasible Successor*** ($\text{RD} < \text{FD}$), a rota deixa o estado `Passive` e entra em `Active`, disparando pacotes **Query (`Opcode 3`)** para os vizinhos na tentativa de encontrar um caminho alternativo livre de loop.

- **Risco estrutural de redes grandes:** queries se propagam de salto em salto até encontrarem um vizinho com rota válida, um *Feasible Successor*, uma fronteira de sumarização ou um roteador *stub*.
- **Impacto em Dual-Stack (IPv4 + IPv6):** no *Named Mode*, cada *address-family* mantém sua própria tabela de topologia e máquina de estados, mas enlaces congestionados ou falhas de controle podem afetar ambos os planos simultaneamente.

```mermaid
flowchart TD
    A["Perda do Successor"]:::startNode --> B{"Existe Feasible Successor?"}:::decision
    B -- "Sim (RD &lt; FD)" --> C["Promocao Local Instantanea - Sem Query"]:::success
    B -- "Nao" --> D["Rota entra em estado ACTIVE"]:::warning
    D --> E["Envia Query (Opcode 3) aos vizinhos"]:::process
    E --> F{"Todos os Replies retornam antes do timer?"}:::decision
    F -- "Sim" --> G["Retorna a PASSIVE e converge"]:::success
    F -- "Nao" --> H["SIA-Query (Opcode 10) / SIA-Reply (Opcode 11)"]:::warning
    H --> I{"Resposta chega no 2o ciclo?"}:::decision
    I -- "Sim" --> G
    I -- "Nao" --> J["Reset da adjacencia / Stuck-in-Active"]:::danger

    classDef startNode fill:#334155,stroke:#94a3b8,stroke-width:2px,color:#f8fafc
    classDef process fill:#1e40af,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef decision fill:#4c1d95,stroke:#a78bfa,stroke-width:2px,color:#f8fafc
    classDef success fill:#166534,stroke:#4ade80,stroke-width:2px,color:#f8fafc
    classDef warning fill:#b45309,stroke:#fbbf24,stroke-width:2px,color:#f8fafc
    classDef danger fill:#991b1b,stroke:#f87171,stroke-width:2px,color:#f8fafc

```

---

## 2. Stuck-in-Active (SIA): Anatomia, Opcodes e Diagnóstico

**SIA** não é um *opcode* isolado de falha, mas um **estado de convergência** em que um prefixo permanece em `Active` porque uma ou mais `Query`s não recebem `Reply` dentro da janela esperada.

### 2.1. Temporizadores e Mecanismo SIA

| Parâmetro / Conceito      | Comportamento Esperado                                     | Efeito no Diagnóstico                                                                                             |
| :---                      | :---                                                       | :---                                                                                                              |
| **Active Timer**          | Janela de espera por `Reply` (padrão clássico: 3 minutos). | Ao atingir metade do tempo, o roteador pode emitir **SIA-Query (`10`)** e esperar **SIA-Reply (`11`)**.           |
| **Stuck-in-Active (SIA)** | Vizinho não responde mesmo após sondagem SIA.              | Em cenários críticos, o roteador pode derrubar a adjacência com o vizinho não responsivo para destravar a tabela. |
| **Estado `Quiescent`**    | Interface sem respostas pendentes na `topology summary`.   | Indica ausência de consultas abertas no momento da coleta.                                                        |

### 2.2. Causas Comuns em Laboratório e Produção

- **Bloqueio ou perda seletiva de pacotes:** ACLs, *control-plane policing* ou *drops* unidirecionais impedindo `Reply` (`4`) ou `SIA-Reply` (`11`).
- **Domínio de Query excessivo:** topologias em malha sem sumarização ou sem *stub routing* em bordas.
- **Incompatibilidade / falhas de transporte ou autenticação:** *resyncs* repetidos, filas saturadas ou problemas de serialização em enlaces lentos.
- **Confusão de leitura em capturas:** `Delay: Infinity` e `Hop Count: 255` em um `Reply (4)` indicam retirada/inalcançabilidade de rota, não necessariamente um SIA consumado.

![CAUSAS](./Imagens/01.png)

---

## 3. EIGRP Stub Routing (Equivalente Funcional a "Áreas Stub" no EIGRP)

Diferente do OSPF, **o EIGRP não possui áreas stub**; o mecanismo equivalente é o **EIGRP Stub Routing**, configurado no nível do processo/VR/*address-family* para restringir o papel de um roteador de borda (*leaf*/*spoke*).

### 3.1. Como o Stub Reduz o SIA

1. **Supressão de Queries:** quando um roteador anuncia-se como *stub* nos pacotes `Hello`, os vizinhos **não enviam `Query`s** para ele durante a convergência.
2. **Controle de anúncios:** limita os prefixos originados/repassados pelo *stub* para o core/agregação, reduzindo churn na tabela de topologia.

### 3.2. Opções Principais de Stub (Named Mode)

| Opção                                | O que Anuncia ao Vizinho                                           | Uso Típico / Observação de Exame                         |
| :---                                 | :---                                                               | :---                                                     |
| **Padrão (`connected` + `summary`)** | Rotas *connected* (dentro do escopo EIGRP) e rotas de sumarização. | Base para *spokes* simples sem trânsito.                 |
| **`receive-only`**                   | Nenhum prefixo (apenas recebe rotas).                              | Evita totalmente que o *spoke* seja usado como trânsito. |
| **`static`**                         | Rotas estáticas redistribuídas (quando aplicável).                 | Bordas com rotas estáticas locais.                       |
| **`redistributed`**                  | Rotas redistribuídas de outros protocolos.                         | Gateways de redistribuição controlados.                  |
| **`leak-map`**                       | Permite vazar prefixos específicos que seriam suprimidos.          | Exceções cirúrgicas sem abrir mão do escopo *stub*.      |

```mermaid
flowchart LR
    CORE[Core / Agregacao EIGRP] -- "Sem Queries para o prefixo" --> STUB[Roteador Stub / Borda]
    STUB -- "Hello com Stub Flags" --> CORE
    STUB -. "Apenas rotas permitidas / leak-map" .-> CORE
```

![QUERY](./Imagens/02.png)

---

## 4. Boas Práticas de Validação (CLI e Wireshark)

- **Estado da FSM e pendências:** `show eigrp address-family <ipv4|ipv6> topology active` e `topology summary` (checar `pending replies` e interfaces quiescentes).
- **Capacidades do vizinho:** `show eigrp address-family <ipv4|ipv6> neighbors detail` (confirmar *stub peer* e *flags*).
- **Histórico de eventos:** `show logging | include SIA|ACTIVE|DUAL|NBRCHANGE`.
- **Captura seletiva:** `eigrp && (eigrp.opcode == 3 || eigrp.opcode == 4 || eigrp.opcode == 10 || eigrp.opcode == 11)` para isolar consultas, respostas e sondagens SIA.
- **Debug com disciplina:** usar `debug eigrp fsm` apenas em janelas curtas de teste e encerrar com `undebug all`.

---

## 🧪 Pronto para Testar seu Conhecimento?

Parabéns por concluir a base teórica de **SIA, Convergência DUAL e EIGRP Stub Routing** (complementando Cálculo de Métrica, Wide Metrics, ECMP, UCMP e Filtragem de Rotas no EIGRP — Tópico 3.2.a do CCNP ENCOR)!

Revise os conceitos críticos antes de partir para a bancada prática no EVE-NG:

- **SIA vs. Opcode:** SIA é um estado de convergência na máquina DUAL (não um *opcode* isolado), investigado com `topology active`, `topology summary`, logs e `debug eigrp fsm`, enquanto o fio mostra `Query (3)`, `Reply (4)`, `SIA-Query (10)` e `SIA-Reply (11)`.
- **EIGRP Stub vs. Áreas Stub:** EIGRP não possui áreas stub como o OSPF; o *stub routing* limita anúncios de borda e **impede o envio de Queries** aos vizinhos *stub*.
- **Controle de Escopo (`leak-map` e Sumarização):** combinar *stub*, sumarização na agregação e *leak-map* reduz o domínio de falha e acelera a convergência em redes Dual-Stack.
- **Leitura Crítica de Evidências:** *resyncs* pontuais ou rotas retiradas (`Delay: Infinity`) não equivalem a SIA sem pendência real de `Reply` ou expiração do *active timer*.

Agora é o momento de consolidar o aprendizado e testar sua rapidez e precisão em questões no mesmo formato cobrado no exame de certificação.

---

👉 **Acesse os simulados de Métrica Composta, Wide Metrics, ECMP, UCMP e Filtragem no EIGRP (CCNP ENCOR 350-401)**

🔗 [Abrir Simulados — Módulo 09](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/)

**Simulados temáticos:**

**Simulados temáticos (base de apoio — alinhar títulos aos arquivos finais de SIA/Stub):**

1. [Convergência DUAL, Estados Passive/Active e Origem de Query (Opcode 3)](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/01.html)
2. [Stuck-in-Active (SIA), Active Timer e Sondagem SIA-Query (10) / SIA-Reply (11)](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/02.html)
3. [Diagnóstico na CLI (topology active, summary, logs e debug eigrp fsm) vs. Wireshark](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/03.html)
4. [EIGRP Stub Routing no Named Mode (connected, summary, receive-only, static, redistributed)](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/04.html)
5. [Controle de Escopo com leak-map, Sumarização e EIGRP Stub vs. Áreas OSPF](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/05.html)

**Simulado completo do Módulo 09:** [50 questões — 75 minutos](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/completo.html)

**📊 Painel de Estatísticas:** [Acompanhe seu desempenho](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/dashboard.html)