# Layer 3 Infrastructure: EIGRP (Parte 06) — Prevenção e Tratamento de Loops, Convergência e Contenção de Queries

- [Layer 3 Infrastructure: EIGRP (Parte 06) — Prevenção e Tratamento de Loops, Convergência e Contenção de Queries](#layer-3-infrastructure-eigrp-parte-06--prevenção-e-tratamento-de-loops-convergência-e-contenção-de-queries)
  - [🎯 Objetivo e Contexto na Trilha CCNP ENCOR (350-401)](#-objetivo-e-contexto-na-trilha-ccnp-encor-350-401)
  - [Como Este Documento Deve Ser Lido](#como-este-documento-deve-ser-lido)
  - [1. Arquitetura de Defesa Contra Loops no EIGRP](#1-arquitetura-de-defesa-contra-loops-no-eigrp)
  - [2. Split Horizon e Poison Reverse no EIGRP](#2-split-horizon-e-poison-reverse-no-eigrp)
    - [Regras de Propagação na Interface e Exceções de Topologia](#regras-de-propagação-na-interface-e-exceções-de-topologia)
    - [Poison Reverse e Sinalização de Inalcançabilidade](#poison-reverse-e-sinalização-de-inalcançabilidade)
    - [Configuração em Classic Mode vs. Named Mode](#configuração-em-classic-mode-vs-named-mode)
  - [3. Feasibility Condition (FC): A Garantia Matemática do DUAL](#3-feasibility-condition-fc-a-garantia-matemática-do-dual)
    - [Por Que RD \< FD Impede Loops Sem Mapa Global](#por-que-rd--fd-impede-loops-sem-mapa-global)
    - [Cenário Prático: Qualificação e Rejeição na Topology Table](#cenário-prático-qualificação-e-rejeição-na-topology-table)
  - [4. Convergência Ativa, Propagação de Queries e Stuck-in-Active (SIA)](#4-convergência-ativa-propagação-de-queries-e-stuck-in-active-sia)
    - [Ciclo de Vida da Rota: Passive (`P`) → Active (`A`) → Passive (`P`)](#ciclo-de-vida-da-rota-passive-p--active-a--passive-p)
    - [Anatomia do Stuck-in-Active (SIA) e Sondagem SIA-Query / SIA-Reply](#anatomia-do-stuck-in-active-sia-e-sondagem-sia-query--sia-reply)
    - [Contenção Arquitetural: Query Boundaries (Stub e Sumarização)](#contenção-arquitetural-query-boundaries-stub-e-sumarização)
  - [5. Prevenção de Loops em Rotas Externas (`D EX`) e Redistribuição](#5-prevenção-de-loops-em-rotas-externas-d-ex-e-redistribuição)
    - [O Papel do External Router-ID (Originating Router-ID)](#o-papel-do-external-router-id-originating-router-id)
    - [Riscos em Redistribuição Bidirecional e Controles de Borda](#riscos-em-redistribuição-bidirecional-e-controles-de-borda)
  - [6. Sumarização Manual e Descarte Local com Null0 (AD 5)](#6-sumarização-manual-e-descarte-local-com-null0-ad-5)
  - [7. Resumo para Revisão e Próximos Passos](#7-resumo-para-revisão-e-próximos-passos)
  - [🧪 Pronto para Testar seu Conhecimento?](#-pronto-para-testar-seu-conhecimento)
  - [🧪 Próximos Passos](#-próximos-passos)

---

## 🎯 Objetivo e Contexto na Trilha CCNP ENCOR (350-401)


Este documento consolida os mecanismos formais de prevenção, detecção e contenção de loops de roteamento no **EIGRP** voltados ao exame **CCNP ENCOR 350-401** (tópico **3.2.a**), conectando a fundamentação matemática do algoritmo **DUAL** à operação em redes multicaminho e ambientes com redistribuição.

Diferente de protocolos *Distance Vector* legados que dependiam de temporizadores de *holddown* e contagem até o infinito (*count-to-infinity*), o EIGRP elimina loops por construção algorítmica e regras determinísticas de propagação. Ao longo desta etapa, o material aprofunda as regras de interface (*Split Horizon* e *Poison Reverse*), a condição matemática de viabilidade (*Feasibility Condition*), o tratamento de consultas e estados *Stuck-in-Active (SIA)* e a blindagem contra loops em rotas externas e sumarizadas — preparando a base técnica para a validação em topologias redundantes com múltiplos roteadores no **EVE-NG**.

Este documento consolida os mecanismos formais de **prevenção, detecção e contenção de loops de roteamento no EIGRP** voltados ao exame **CCNP ENCOR 350-401** (tópico **3.2.a**), conectando a fundamentação matemática do algoritmo **DUAL** à operação em redes multicaminho e ambientes com redistribuição.

---

## Como Este Documento Deve Ser Lido

A progressão deste guia vai da proteção na borda da interface até o controle de rotas externas e expansão de topologia:

1. **Camadas de Defesa:** Entenda como *Split Horizon*, *Poison Reverse*, *Feasibility Condition*, *Query Boundaries* e *Null0* atuam em conjunto sem redundância cega.
2. **Regras de Interface:** Domine quando o *Split Horizon* deve permanecer ativo e em quais topologias (*Hub-and-Spoke* multi-acesso) sua desativação é necessária.
3. **Validação Matemática ($RD < FD$):** Veja na prática como o DUAL diferencia caminhos de contingência seguros de caminhos potencialmente cíclicos.
4. **Convergência e Rotas Externas:** Compreenda a transição *Active*, a prevenção de *SIA* e o bloqueio de loops em cenários de redistribuição (`D EX`).

---

## 1. Arquitetura de Defesa Contra Loops no EIGRP

Em protocolos *Distance Vector* clássicos, um roteador conhece apenas a distância informada pelo vizinho, sem visibilidade da topologia completa — o que abre margem para ciclos de encaminhamento quando um enlace falha. O EIGRP resolve esse problema por meio de **cinco barreiras complementares**:

| Mecanismo de Defesa                           | Camada de Atuação                   | Problema que Resolve                                                                           | Impacto Operacional                                                                |
| :---                                          | :---                                | :---                                                                                           | :---                                                                               |
| **Split Horizon**                             | Interface de saída                  | Impede devolução de rotas pela mesma interface por onde foram aprendidas                       | Reduz anúncios redundantes em segmentos ponto a ponto e broadcast                  |
| **Poison Reverse**                            | Sinalização de atualização          | Informa explicitamente métrica infinita (`inaccessible`) para rotas invalidadas ou específicas | Acelera o descarte de caminhos inválidos pelos vizinhos                            |
| **Feasibility Condition ($RD < FD$)**         | Motor matemático DUAL               | Valida se um vizinho está estritamente mais próximo do destino do que o roteador local         | Garante troca imediata para *Feasible Successor* com zero risco de loop            |
| **Diffusing Computation (`Query` / `Reply`)** | Sincronização distribuída           | Coordena o recálculo entre vizinhos quando não há rota de contingência pré-aprovada            | Congela o recálculo local até confirmar que nenhum vizinho depende da rota perdida |
| **Rota `Null0` e *External Router-ID***       | Borda, sumarização e redistribuição | Descarta prefixos não alocados dentro de sumários e bloqueia reimportação de rotas externas    | Evita loops via rota padrão (`0.0.0.0/0`) e ciclos em redistribuição mútua         |

```mermaid
flowchart TD
    A[Evento de Roteamento ou Falha de Enlace] --> B{Caminho Alternativo Local?}
    B -- Sim --> C[Feasibility Condition: RD < FD]
    C -- Atendida --> D[Promove Feasible Successor sem Loop]
    C -- Não Atendida --> E[Inicia Diffusing Computation: Query / Reply]
    B -- Não --> E
    E --> F[Split Horizon / Poison Reverse Controlam Propagação]
    F --> G[Null0 e External RID Protegem Sumários e Redistribuição]

    style D fill:#d4edda,color:#155724,stroke:#c3e6cb
    style E fill:#fff3cd,color:#856404,stroke:#ffeeba
    style G fill:#cce5ff,color:#004085,stroke:#b8daff
```

---

## 2. Split Horizon e Poison Reverse no EIGRP

### Regras de Propagação na Interface e Exceções de Topologia

A regra de **Split Horizon** determina que um roteador **nunca deve anunciar uma rota de volta pela mesma interface através da qual essa rota foi aprendida**. Como o EIGRP é orientado a eventos (*bounded updates*), essa regra se aplica tanto na sincronização inicial quanto nas atualizações incrementais subsequentes.

- **Quando manter ativo (padrão):** Em enlaces ponto a ponto, redes Ethernet multi-acesso malhadas e topologias hierárquicas tradicionais, o *Split Horizon* habilitado evita anúncios circulares desnecessários.
- **Quando desativar (exceção clássica):** Em topologias **Hub-and-Spoke** operando sobre uma única interface física ou multiponto no roteador *Hub* (como túneis **DMVPN Phase 1** ou subinterfaces multiponto Frame Relay), o *Hub* recebe rotas de `Spoke-1` pela interface `Tunnel0` e precisa reanunciá-las para `Spoke-2` **pela mesma interface `Tunnel0`**. Com o *Split Horizon* ativo, o *Hub* bloqueia esse repasse e os *Spokes* não enxergam os prefixos uns dos outros.

### Poison Reverse e Sinalização de Inalcançabilidade

O **Poison Reverse** complementa o *Split Horizon* ao anunciar uma rota com **métrica infinita** (*Delay* ajustado para o valor máximo/inalcançável, representado como `4294967295` na métrica clássica) para sinalizar explicitamente aos vizinhos que aquele caminho deixou de ser válido.

No EIGRP, o envio de anúncios com métrica infinita ocorre de forma direcionada em eventos específicos:

1. **Perda de rota sem alternativa imediata:** Quando um prefixo se torna inalcançável, o roteador dispara *Updates* ou *Queries* com métrica infinita para forçar a invalidação imediata nos vizinhos.
2. **Mudança de interface de saída (*Successor*):** Se o roteador passa a alcançar um destino por uma nova interface `Gi2` (antes alcançado via `Gi1`), ele envia um anúncio de métrica infinita pela antiga interface `Gi1` caso o vizinho anterior pudesse utilizá-lo como trânsito.

### Configuração em Classic Mode vs. Named Mode

No **EIGRP Named Mode**, o controle de *Split Horizon* é configurado dentro do contexto **`af-interface`**, diferentemente do *Classic Mode* onde o comando reside diretamente no modo de configuração da interface:

```text
! --- Classic Mode (configuração na interface física/lógica) ---
R_HUB(config)# interface Tunnel0
R_HUB(config-if)# no ip split-horizon eigrp 100
R_HUB(config-if)# exit

! --- Named Mode (configuração dentro de af-interface) ---
R_HUB(config)# router eigrp ENCOR_LAB
R_HUB(config-router)# address-family ipv4 unicast autonomous-system 100
R_HUB(config-router-af)# af-interface Tunnel0
R_HUB(config-router-af-interface)# no split-horizon
R_HUB(config-router-af-interface)# exit-af-interface
R_HUB(config-router-af)# exit-address-family
```

> ⚠️ **Nota Operacional (IPv6):** Para EIGRPv6 em *Named Mode*, o comando segue a mesma hierarquia sob `address-family ipv6 unicast autonomous-system <AS>` → `af-interface <interface>` → `no split-horizon`.

---

## 3. Feasibility Condition (FC): A Garantia Matemática do DUAL

Enquanto o *Split Horizon* atua apenas no nível de interface local, a **Feasibility Condition (FC)** fornece garantia matemática de *loop-freedom* em toda a malha de roteamento, mesmo em topologias triangulares ou parcialmente malhadas com múltiplos caminhos assimétricos.

### Por Que RD < FD Impede Loops Sem Mapa Global

Para cada prefixo na *Topology Table*, o algoritmo DUAL compara dois valores:

- **Feasible Distance ($FD$):** A menor métrica total calculada localmente pelo roteador até o destino (via *Successor*).
- **Reported Distance ($RD$) / Advertised Distance ($AD$):** A métrica total que o vizinho reporta ter a partir dele próprio até o destino.

A **Feasibility Condition** exige que, para ser qualificado como **Feasible Successor (FS)**, o vizinho satisfaça estritamente:

$$\text{RD}_{\text{vizinho}} < \text{FD}_{\text{local}}$$

**Prova lógica contra loops:**  
Suponha que um vizinho `R3` estivesse alcançando o destino `10.99.0.0/24` passando de volta pelo roteador local `R1`. Nesse caso, o custo anunciado por `R3` ($\text{RD}_{R3}$) teria que ser igual à melhor distância de `R1` ($\text{FD}_{R1}$) somada ao custo do enlace entre `R3` e `R1`:

$$\text{RD}_{R3} = \text{FD}_{R1} + \text{Custo}(R3 \rightarrow R1) \implies \text{RD}_{R3} > \text{FD}_{R1}$$

Logo, sempre que $\text{RD}_{\text{vizinho}} < \text{FD}_{\text{local}}$, é matematicamente impossível que o caminho do vizinho passe pelo roteador local. Observe que a condição exige **estritamente menor (`<`)** — se $\text{RD} = \text{FD}$, o caminho **não** é aceito como *Feasible Successor*.

### Cenário Prático: Qualificação e Rejeição na Topology Table

Considere o roteador `R1` avaliando três vizinhos (`R2`, `R3` e `R4`) para alcançar a rede `192.168.50.0/24`:

```mermaid
flowchart LR
    R1["R1<br/>(Origem Local)"] -- "Custo Link: 256" --> R2["R2 (Successor)<br/>RD = 2816<br/>Total = 3072"]
    R1 -- "Custo Link: 512" --> R3["R3 (Feasible Successor)<br/>RD = 2816 (< FD 3072)<br/>Total = 3328"]
    R1 -- "Custo Link: 256" --> R4["R4 (Rejeitado como FS)<br/>RD = 3072 (= FD 3072)<br/>Total = 3328"]

    R2 --> DEST(("192.168.50.0/24"))
    R3 --> DEST
    R4 --> DEST

    style R2 fill:#d4edda,color:#155724,stroke:#c3e6cb
    style R3 fill:#cce5ff,color:#004085,stroke:#b8daff
    style R4 fill:#f8d7da,color:#721c24,stroke:#f5c6cb
```

- **Via `R2`:** Menor métrica total (`3072`). Eleito **Successor** e instalado na *RIB*, fixando $\text{FD}_{\text{local}} = 3072$.
- **Via `R3`:** Métrica total maior (`3328`), mas $\text{RD} = 2816 < 3072$. Satisfaz a *Feasibility Condition* e permanece engatilhado como **Feasible Successor**.
- **Via `R4`:** Possui exatamente a mesma métrica total de `R3` (`3328`), porém sua $\text{RD} = 3072$ não é estritamente menor que $\text{FD} = 3072$. Permanece visível apenas com `show ip eigrp topology all-links` e **não** pode assumir sem antes passar por um ciclo de *Query*.

---

## 4. Convergência Ativa, Propagação de Queries e Stuck-in-Active (SIA)

### Ciclo de Vida da Rota: Passive (`P`) → Active (`A`) → Passive (`P`)

Quando o enlace do *Successor* falha, o comportamento do DUAL divide-se em dois caminhos bem definidos:

1. **Convergência Local (Com *Feasible Successor*):** A rota permanece em estado **Passive (`P`)**. O *Feasible Successor* de menor métrica é promovido instantaneamente a *Successor* na *RIB*, sem envio de pacotes *Query* aos vizinhos. A convergência ocorre em milissegundos.
2. **Computação Difusa (Sem *Feasible Successor*):** A rota transita para o estado **Active (`A`)**. O roteador registra todos os vizinhos adjacentes como pendentes de resposta, envia pacotes **Query** confiáveis (com *Delay* infinito) e aguarda os respectivos **Reply** em unicast antes de eleger um novo *Successor* e retornar ao estado **Passive (`P`)**.

```mermaid
stateDiagram-v2
    [*] --> Passive : Rota Instalada</br>(Successor Eleito)
    Passive --> Passive : Falha do Successor COM</br>Feasible Successor (Failover </br>Imediato / Zero Queries)
    Passive --> Active : Falha do Successor SEM</br> Feasible Successor</br>(Envia Queries e Aguarda</br> Replies)
    Active --> Active : Recebe SIA-Query na</br>metade do Active Timer</br>(Responde SIA-Reply se</br> ainda aguarda downstream)
    Active --> Passive : Todos os Replies</br>Recebidos (Recalcula FD </br>e Elege Novo Successor)
    Active --> SIA_Reset : Active Timer Expira</br> sem Reply (Derruba</br> Adjacência com Vizinho</br> Travado)
    SIA_Reset --> Passive : Reconstrói Vizinhança</br> e Tabela
```

### Anatomia do Stuck-in-Active (SIA) e Sondagem SIA-Query / SIA-Reply

O **Active Timer** padrão no Cisco IOS / IOS-XE é de **3 minutos (180 segundos)**. Se um roteador em estado *Active* não receber o *Reply* de um ou mais vizinhos dentro desse prazo, a rota entra em condição **Stuck-in-Active (SIA)** e o roteador encerra a adjacência com o(s) vizinho(s) que não responderam (`%DUAL-3-SIA: Route ... stuck-in-active state`).

Em redes grandes com múltiplos saltos em série, um roteador intermediário (`R2`) pode demorar para responder a `R1` simplesmente porque ainda está aguardando a resposta de um roteador mais distante (`R3` ou `R4`). Para evitar que `R1` derrube indevidamente a adjacência com `R2`, o EIGRP implementa a sondagem **SIA-Query / SIA-Reply**:

- **Aos 90 segundos (50% do *Active Timer*):** Se `R1` ainda não recebeu o *Reply* de `R2`, envia um pacote **SIA-Query** perguntando se `R2` continua operacional e processando a consulta.
- **Resposta e renovação:** Se `R2` estiver ativo e aguardando vizinhos *downstream*, responde com **SIA-Reply**, fazendo `R1` renovar o temporizador de espera por mais 90 segundos (até o limite de 3 sondagens / 270 segundos adicionais em implementações modernas).
- **Falha real:** Se `R2` não responder nem ao *Reply* original nem aos *SIA-Queries*, `R1` confirma que há falha de comunicação/processamento em `R2` e reinicia apenas aquela adjacência.

### Contenção Arquitetural: Query Boundaries (Stub e Sumarização)

Boas práticas de arquitetura EIGRP evitam tempestades de *Queries* delimitando **Query Boundaries** — pontos onde a propagação de consultas é interrompida:

1. **Roteadores EIGRP Stub (`eigrp stub`):** Um roteador configurado como *Stub* informa nos pacotes *Hello* que não atua como trânsito. Os roteadores *Hub* ou de distribuição **suprimem completamente o envio de *Queries*** para qualquer vizinho *Stub*.
2. **Sumarização Manual na Interface:** Quando um roteador recebe uma *Query* para um prefixo específico (ex.: `10.50.12.0/24`), mas possui apenas uma **rota sumarizada** (ex.: `10.50.0.0/16`) cobrindo aquele endereço sem o prefixo específico ativo, ele responde imediatamente com um **Reply** informando que a rede é inalcançável e **não propaga a *Query* adiante**.
3. **Filtro de Rotas (*Distribute-List* / *Prefix-List*):** Se um roteador recebe uma *Query* para um prefixo que não existe em sua *Topology Table*, ele responde imediatamente com *Reply* de inalcançabilidade sem encaminhar a consulta para outros vizinhos.

---

## 5. Prevenção de Loops em Rotas Externas (`D EX`) e Redistribuição

Rotas aprendidas de outros protocolos (OSPF, BGP, rotas estáticas ou conectadas redistribuídas) entram no domínio EIGRP como **rotas externas (`D EX`)**, com **Administrative Distance padrão de `170`** (contra `90` das rotas internas `D`). Como essas rotas vêm de fora do algoritmo DUAL nativo, exigem controles adicionais contra loops.

### O Papel do External Router-ID (Originating Router-ID)

Todo pacote *Update* que transporta uma rota externa (`D EX`) carrega um campo específico com o **Originating Router-ID** — o *Router-ID* do roteador EIGRP que originalmente redistribuiu aquela rota para dentro do AS.

- **Regra nativa de prevenção de loop:** Quando um roteador EIGRP recebe uma rota externa cujo **Originating Router-ID é igual ao seu próprio `eigrp router-id`**, ele **descarta silenciosamente** a rota e não a instala na *Topology Table* nem na *RIB*.
- **Impacto operacional:** É por essa razão que **Router-IDs duplicados** no EIGRP não impedem a formação de adjacência entre vizinhos diretos, mas quebram a propagação de rotas externas sempre que o anúncio passa por um roteador com o mesmo RID de origem.

### Riscos em Redistribuição Bidirecional e Controles de Borda

Quando dois roteadores de borda (`ASBR-1` e `ASBR-2`) realizam **redistribuição mútua** entre EIGRP e outro domínio (como OSPF), surge o risco clássico de **feedback de rota (domain loop)**:

1. `ASBR-1` redistribui uma rota do OSPF (AD `110`) para o EIGRP como `D EX` (AD `170`).
2. `ASBR-2` aprende essa rota via EIGRP (`D EX`, AD `170`). Como o OSPF do próprio `ASBR-2` também conhece a rota original com AD `110` (`110 < 170`), a AD mais baixa do OSPF protege `ASBR-2` nesse sentido.
3. **O perigo inverso:** Se uma rota nativa do EIGRP (AD `90`) for redistribuída por `ASBR-1` para dentro do OSPF (AD `110`), `ASBR-2` aprenderá a mesma rota tanto pelo EIGRP interno (`AD 90`) quanto pelo OSPF (`AD 110`). Porém, se a métrica ou política preferir o caminho redistribuído, ou se o enlace interno EIGRP falhar e `ASBR-2` redistribuir a rota de volta do OSPF para o EIGRP, cria-se um loop de roteamento.

**Controles obrigatórios em redistribuição:**

- **Route Tags (`route-map` + `set tag` / `match tag`):** Marcar rotas redistribuídas na saída de um domínio e bloquear sua reentrada no ponto de borda oposto.
- **Filtragem por *Prefix-List*:** Restringir explicitamente quais prefixos podem cruzar a fronteira de redistribuição em cada sentido.
- **Preservação de *Router-IDs* únicos:** Garantir unicidade determinística de `eigrp router-id` via interface `Loopback0` ou configuração explícita.

---

## 6. Sumarização Manual e Descarte Local com Null0 (AD 5)

Ao sumarizar prefixos em uma interface EIGRP (`summary-address`), o roteador instala automaticamente uma **rota de descarte para `Null0`** com **Administrative Distance `5`** na tabela de roteamento local.

Essa rota funciona como mecanismo essencial contra loops de encaminhamento:

- Imagine que `R1` sumariza `10.10.0.0/22` (agrupando `10.10.0.0/24` e `10.10.1.0/24`) para o roteador de núcleo `R_CORE`, e possui uma rota padrão `0.0.0.0/0` apontando de volta para `R_CORE` para acesso à Internet.
- Se um pacote destinado a `10.10.3.50` (uma sub-rede ainda não alocada dentro do bloco `/22`) chegar a `R_CORE`, `R_CORE` o encaminhará para `R1` seguindo o sumário `10.10.0.0/22`.
- Sem a rota `Null0`, `R1` não encontraria `10.10.3.0/24` específico e devolveria o pacote para `R_CORE` pela rota padrão `0.0.0.0/0`, gerando um **loop de pacotes** até o TTL expirar.
- Com a rota sumarizada `10.10.0.0/22 via Null0` instalada localmente, a regra de **Longest Prefix Match** (`/22` vence `/0`) faz `R1` descartar o pacote imediatamente.

```text
! --- Sumarização no Named Mode com geração automática de rota Null0 (AD 5) ---
R1(config)# router eigrp ENCOR_LAB
R1(config-router)# address-family ipv4 unicast autonomous-system 100
R1(config-router-af)# af-interface GigabitEthernet1
R1(config-router-af-interface)# summary-address 10.10.0.0 255.255.252.0
R1(config-router-af-interface)# exit-af-interface
R1(config-router-af)# exit-address-family
```

---

## 7. Resumo para Revisão e Próximos Passos

- **Defesa em Camadas:** O EIGRP previne loops combinando *Split Horizon*, *Poison Reverse*, *Feasibility Condition* ($RD < FD$), computação difusa (`Query`/`Reply`), *Query Boundaries*, *External Router-ID* e rotas `Null0` (`AD 5`).
- **Split Horizon:** Ativo por padrão; deve ser desativado (`no split-horizon` sob `af-interface`) apenas em topologias *Hub-and-Spoke* onde anúncios precisam entrar e sair pela mesma interface lógica/multiponto.
- **Feasibility Condition:** Exige estritamente $\text{RD}_{\text{vizinho}} < \text{FD}_{\text{local}}$ para eleger um *Feasible Successor* livre de loops e permitir convergência instantânea sem *Queries*.
- **Queries e SIA:** Sem *Feasible Successor*, a rota entra em estado *Active (`A`)*; sondagens *SIA-Query* / *SIA-Reply* aos `90s` evitam quedas falsas de adjacência, enquanto *EIGRP Stub* e sumarização contêm a propagação de consultas.
- **Rotas Externas e Sumários:** O *Originating Router-ID* bloqueia a reimportação de rotas externas pelo próprio roteador de origem, e a rota `Null0` (`AD 5`) elimina loops causados por tráfego destinado a sub-redes vagas dentro de blocos sumarizados.

---

## 🧪 Pronto para Testar seu Conhecimento?

Parabéns por concluir a base teórica de **Prevenção e Tratamento de Loops, Convergência e Contenção de Queries no EIGRP** (Tópico 3.2.a do CCNP ENCOR)!

Revise os conceitos críticos antes de partir para a bancada multi-roteador:

- **Condição de Viabilidade:** $\text{RD} < \text{FD}$ (igualdade $\text{RD} = \text{FD}$ **não** qualifica *Feasible Successor*).
- **Estados DUAL:** `P` (*Passive* = estável) vs. `A` (*Active* = aguardando *Replies* às *Queries*).
- **Temporizadores SIA:** *Active Timer* de `3 min` (`180s`), com disparo de *SIA-Query* na metade do tempo (`90s`).
- **Distâncias Administrativas:** Interna `90`, Externa `170` e Sumário local `Null0` igual a `5`.

Agora é o momento de consolidar o aprendizado e testar sua rapidez e precisão em questões no mesmo formato cobrado no exame de certificação.

👉 **Acesse os simulados de Prevenção e Tratamento de Loops no EIGRP (CCNP ENCOR 350-401)**

🔗 [Abrir Simulados — Módulo 07](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/07%20-%20Split_Horizon_Poison_Reverse_Feasibilit_Condition/Arquivos/Simulado/)

**Simulados temáticos:**

1. [Split Horizon, Poison Reverse e Regras de Propagação na Interface](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/07%20-%20Split_Horizon_Poison_Reverse_Feasibilit_Condition/Arquivos/Simulado/01.html)
2. [Feasibility Condition (RD < FD), Successor e Feasible Successor](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/07%20-%20Split_Horizon_Poison_Reverse_Feasibilit_Condition/Arquivos/Simulado/02.html)
3. [Estados Passive/Active, Propagação de Queries e SIA-Query / SIA-Reply](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/07%20-%20Split_Horizon_Poison_Reverse_Feasibilit_Condition/Arquivos/Simulado/03.html)
4. [Contenção de Queries, Query Boundaries, Stub e Sumarização com Null0](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/07%20-%20Split_Horizon_Poison_Reverse_Feasibilit_Condition/Arquivos/Simulado/04.html)
5. [Prevenção de Loops em Rotas Externas (D EX) e Convergência Multicaminho](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/07%20-%20Split_Horizon_Poison_Reverse_Feasibilit_Condition/Arquivos/Simulado/05.html)

**Simulado completo do Módulo 07:** [50 questões — 75 minutos](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/07%20-%20Split_Horizon_Poison_Reverse_Feasibilit_Condition/Arquivos/Simulado/completo.html)

**📊 Painel de Estatísticas:** [Acompanhe seu desempenho](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/07%20-%20Split_Horizon_Poison_Reverse_Feasibilit_Condition/Arquivos/Simulado/dashboard.html)

---

## 🧪 Próximos Passos

Expandir a topologia no **EVE-NG** com múltiplos roteadores (`R01`, `R02`, `R03` e `R04` em malha com caminhos redundantes) utilizando **Cisco CSR1000v** e **EIGRP Named Mode** para validar em bancada:

1. **Eleição de *Successor* e *Feasible Successor*:** Manipulação controlada de *Delay* para observar na prática rotas que atendem e rotas que falham na *Feasibility Condition* ($RD < FD$).
2. **Failover Instantâneo vs. Transição *Active*:** Medição de convergência via CLI (`show ip eigrp topology`) e Wireshark com e sem *Feasible Successor*.
3. **Contenção de *Queries* e *Split Horizon*:** Validação de *EIGRP Stub*, sumarização com `Null0` e comportamento de *Split Horizon* em cenários de trânsito.