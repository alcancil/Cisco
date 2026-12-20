# Laboratório Prático EIGRP Named Mode: Manipulação de Métrica, ECMP/UCMP e Filtragem de Rotas

* [Laboratório Prático EIGRP Named Mode: Manipulação de Métrica, ECMP/UCMP e Filtragem de Rotas](#laboratório-prático-eigrp-named-mode-manipulação-de-métrica-ecmpucmp-e-filtragem-de-rotas)
  * [🎯 Objetivo e Escopo Operacional](#-objetivo-e-escopo-operacional)
  * [Topologia da Bancada no EVE-NG (`R01`–`R04`)](#topologia-da-bancada-no-eve-ng-r01r04)
  * [1. Baseline Operacional e EIGRP Named Mode](#1-baseline-operacional-e-eigrp-named-mode)
  * [2. Manipulação de Métrica, Wide Metrics vs. RIB e ECMP/UCMP (`variance`)](#2-manipulação-de-métrica-wide-metrics-vs-rib-e-ecmpucmp-variance)
    * [Ajuste de `delay` vs. `bandwidth` e `offset-list`](#ajuste-de-delay-vs-bandwidth-e-offset-list)
    * [Medição da Wide Metric (64 bits) vs. Métrica na RIB (`rib-scale 128`)](#medição-da-wide-metric-64-bits-vs-métrica-na-rib-rib-scale-128)
    * [Ativação de `variance`, *Feasibility Condition* e `traffic share count`](#ativação-de-variance-feasibility-condition-e-traffic-share-count)
  * [3. Filtragem de Prefixos (`distribute-list` e Prefix-List) nas Redes `10.44.1.0/24`–`10.44.3.0/24`](#3-filtragem-de-prefixos-distribute-list-e-prefix-list-nas-redes-1044102410443024)
    * [Controle de Entrada (`in`) e Saída (`out`) em `topology base`](#controle-de-entrada-in-e-saída-out-em-topology-base)
    * [Comportamento em Domínio Plano EIGRP vs. Hierarquia OSPF](#comportamento-em-domínio-plano-eigrp-vs-hierarquia-ospf)
  * [4. Inspeção de Pacotes com Wireshark](#4-inspeção-de-pacotes-com-wireshark)
  * [5. Checklist de Validação e Critérios de Aceitação](#5-checklist-de-validação-e-critérios-de-aceitação)

## 🎯 Objetivo e Escopo Operacional

Este laboratório valida em ambiente multi-roteador no **EVE-NG** (`R01`, `R02`, `R03` e `R04`) a engenharia de métricas e o controle de encaminhamento no **EIGRP Named Mode** (processo `ENCOR_LAB`, `autonomous-system 100`, `address-family ipv4 unicast`), alinhado ao tópico **3.2.a** do **CCNP ENCOR 350-401**.

A execução comprova de forma mensurável dois pilares críticos em redes de produção:

1. **Manipulação de Métrica e ECMP/UCMP:** Ajuste de `delay` nas interfaces, leitura comparativa entre a **Wide Metric** de 64 bits na *Topology Table* e a métrica escalonada na *RIB* (`metric rib-scale`, padrão `128`), além da ativação de `variance` sob a restrição $\text{RD} < \text{FD}$ para observar a distribuição desigual (`traffic share count`).
2. **Filtragem de Prefixos:** Aplicação de `distribute-list` referenciando *IP Prefix-List* dentro de `topology base` para controlar a seleção de caminhos e o anúncio seletivo das sub-redes `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`.

## Topologia da Bancada no EVE-NG (`R01`–`R04`)

A topologia conta com quatro roteadores interligados por enlaces redundantes (`GigabitEthernet0/1` e `GigabitEthernet0/2`) que permitem caminhos de custo igual e desigual entre `R01` (ponto de origem e análise de balanceamento/filtragem) e os prefixos de destino hospedados em `R04` (`10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`).

```mermaid
flowchart LR
    R01["R01<br/>(Origem / UCMP & Filtro)"]
    R02["R02<br/>(Caminho Superior / Gi0/1)"]
    R03["R03<br/>(Caminho Alternativo / Gi0/2)"]
    R04["R04<br/>(Origem Prefixos 10.44.1-3.0/24)"]

    R01 -- "Link A (Gi0/1)<br/>Menor Delay / Caminho Primário" --> R02
    R01 -- "Link B (Gi0/2)<br/>Delay Ajustável / UCMP" --> R03
    R02 -- "Backbone EIGRP" --> R04
    R03 -- "Backbone EIGRP" --> R04

    subgraph PREFIXOS_R04 ["Sub-redes em R04"]
        P1["10.44.1.0/24"]
        P2["10.44.2.0/24"]
        P3["10.44.3.0/24"]
    end

    R04 --- PREFIXOS_R04

    style R01 fill:#cce5ff,color:#004085,stroke:#b8daff
    style R04 fill:#d4edda,color:#155724,stroke:#c3e6cb
```

> `[INSTRUÇÃO PARA GERAÇÃO DE INFOGRÁFICO 01.png (Topologia e Fluxos de Teste R01–R04 no EVE-NG)]`
> **Objetivo visual:** Diagrama de bancada com `R01`, `R02`, `R03` e `R04`, destacando os dois caminhos redundantes a partir de `R01`, os pontos de captura de pacotes (links `R01–R02`, `R01–R03` e `R02–R04`/`R03–R04`) e os prefixos `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24` anunciados por `R04`.
> **Arquivo:** Salvar em `./Imagens/01.png` e referenciar abaixo como `![TOPOLOGIA_LAB_EIGRP](./Imagens/01.png)`.

![TOPOLOGIA_LAB_EIGRP](./Imagens/01.png)

## 1. Baseline Operacional e EIGRP Named Mode

Antes de alterar métricas ou aplicar filtros, estabeleça o processo EIGRP em *Named Mode* em todos os roteadores e verifique que as adjacências estão estáveis e os prefixos `10.44.1.0/24` a `10.44.3.0/24` são aprendidos em `R01`.

```iosx
! --- Exemplo de configuração base em R01 (replicar endereçamento e AS 100 em R02–R04) ---
R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# network 10.0.0.0 0.255.255.255
R01(config-router-af)# topology base
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

```iosx
! --- Comandos de verificação de linha de base em R01 ---
R01# show eigrp address-family ipv4 neighbors
R01# show eigrp address-family ipv4 topology
R01# show ip route eigrp
```

## 2. Manipulação de Métrica, Wide Metrics vs. RIB e ECMP/UCMP (`variance`)

### Ajuste de `delay` vs. `bandwidth` e `offset-list`

Em enlaces de produção, priorize o ajuste de `delay` na interface em vez de `bandwidth` para modificar o custo EIGRP sem alterar políticas de QoS, NetFlow ou contadores baseados na largura de banda nominal da interface. Para ajustes direcionados a prefixos específicos sem alterar o *delay* global do enlace, utilize `offset-list` sob `topology base`.

```iosx
! --- Ajuste de delay na interface de saída para R03 (unidade: dezenas de microssegundos) ---
R01(config)# interface GigabitEthernet0/2
R01(config-if)# delay 100
R01(config-if)# exit

! --- Exemplo de offset-list seletivo sob topology base ---
R01(config)# ip access-list standard ACL_REDES_10_44
R01(config-std-nacl)# permit 10.44.1.0 0.0.0.255
R01(config-std-nacl)# permit 10.44.2.0 0.0.0.255
R01(config-std-nacl)# permit 10.44.3.0 0.0.0.255
R01(config-std-nacl)# exit

R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# topology base
R01(config-router-af-topology)# offset-list ACL_REDES_10_44 in 256000 GigabitEthernet0/2
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

### Medição da Wide Metric (64 bits) vs. Métrica na RIB (`rib-scale 128`)

No **EIGRP Named Mode**, a *Topology Table* exibe a **Wide Metric** de 64 bits (calculada com fator `65536` e atraso em picossegundos), enquanto a *RIB* apresenta o valor escalonado por `metric rib-scale` (padrão `128`):

$$\text{Métrica}_{\text{RIB}} = \frac{\text{Wide Metric}}{\text{rib-scale}} \quad (\text{padrão: } \text{rib-scale} = 128)$$

Registre na tabela abaixo os valores coletados para o prefixo `10.44.1.0/24` em `R01`:

| Caminho / Interface em `R01` | Wide Metric na Topology Table | `rib-scale` Ativo | Métrica Esperada na RIB ($\text{Wide Metric} / 128$) | Métrica Observada em `show ip route` |
| :--- | :--- | :--- | :--- | :--- |
| Caminho via `R02` (`Gi0/1`) | | `128` | | |
| Caminho via `R03` (`Gi0/2`) | | `128` | | |

### Ativação de `variance`, *Feasibility Condition* e `traffic share count`

Para que um caminho alternativo entre na *RIB* em balanceamento desigual (**UCMP**), duas regras devem ser satisfeitas simultaneamente:

1. **Condição de Viabilidade:** $\text{RD}_{\text{alternativo}} < \text{FD}_{\text{Successor}}$ (evita loops de roteamento).
2. **Limite de Variância:** $\text{Métrica}_{\text{alternativo}} < \text{FD}_{\text{Successor}} \times \text{variance}$.

```mermaid
flowchart TD
    A["Rota Candidata em R01<br/>(ex.: 10.44.1.0/24 via R03)"] --> B{"RD < FD do Successor?"}
    B -- Não --> C["Rejeitada do UCMP<br/>(Não é Feasible Successor)"]
    B -- Sim --> D{"Métrica Total < FD × variance?"}
    D -- Não --> E["Fica apenas como Feasible Successor<br/>(Backup sem tráfego ativo)"]
    D -- Sim --> F["Instalada na RIB com UCMP<br/>Traffic Share inverso à métrica"]

    style C fill:#f8d7da,color:#721c24,stroke:#f5c6cb
    style E fill:#fff3cd,color:#856404,stroke:#ffeeba
    style F fill:#d4edda,color:#155724,stroke:#c3e6cb
```

```iosx
! --- Ativação de UCMP em R01 ---
R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# topology base
R01(config-router-af-topology)# variance 3
R01(config-router-af-topology)# traffic-share balanced
R01(config-router-af-topology)# maximum-paths 4
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

```iosx
! --- Validação de Successor, Feasible Successor e Traffic Share Count ---
R01# show eigrp address-family ipv4 topology 10.44.1.0 255.255.255.0
R01# show ip route 10.44.1.0
```

> `[INSTRUÇÃO PARA GERAÇÃO DE INFOGRÁFICO 02.png (Comparativo de Saídas: Topology Table, RIB e Traffic Share em R01)]`
> **Objetivo visual:** Infográfico técnico mostrando o exemplo em `R01` para `10.44.1.0/24` com `variance 3`, ilustrando a conversão `Wide Metric / 128 = Métrica RIB`, a validação $\text{RD} < \text{FD}$ para o *Feasible Successor*, a rejeição de um caminho com $\text{RD} \ge \text{FD}$ mesmo dentro do limite de variância, e a proporção de `traffic share count` na tabela de roteamento.
> **Arquivo:** Salvar em `./Imagens/02.png` e referenciar abaixo como `![UCMP_RIB_VALIDATION](./Imagens/02.png)`.

![UCMP_RIB_VALIDATION](./Imagens/02.png)

## 3. Filtragem de Prefixos (`distribute-list` e Prefix-List) nas Redes `10.44.1.0/24`–`10.44.3.0/24`

### Controle de Entrada (`in`) e Saída (`out`) em `topology base`

No EIGRP Named Mode, a filtragem de rotas é executada dentro de `topology base` utilizando `distribute-list` com **IP Prefix-List**, permitindo bloquear prefixos na recepção (`in`) ou no anúncio (`out`) sem derrubar a vizinhança EIGRP.

Aplique o cenário abaixo para controlar seletivamente as redes `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`:

```iosx
! --- Prefix-List bloqueando 10.44.3.0/24 e permitindo 10.44.1.0/24 e 10.44.2.0/24 ---
R01(config)# ip prefix-list PL_FILTRO_10_44 seq 10 deny 10.44.3.0/24
R01(config)# ip prefix-list PL_FILTRO_10_44 seq 20 permit 10.44.1.0/24
R01(config)# ip prefix-list PL_FILTRO_10_44 seq 30 permit 10.44.2.0/24
R01(config)# ip prefix-list PL_FILTRO_10_44 seq 40 deny 0.0.0.0/0 le 32

! --- Aplicação na entrada (in) em R01 na interface voltada a R03 ---
R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# topology base
R01(config-router-af-topology)# distribute-list prefix PL_FILTRO_10_44 in GigabitEthernet0/2
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

Verifique o comportamento antes e depois do filtro em `R01`:

```iosx
! --- Confirmação de que 10.44.3.0/24 não entra pela interface filtrada e 10.44.1.0/24–10.44.2.0/24 permanecem ---
R01# show ip route 10.44.1.0
R01# show ip route 10.44.2.0
R01# show ip route 10.44.3.0
R01# show eigrp address-family ipv4 topology | include 10\.44\.
```

### Comportamento em Domínio Plano EIGRP vs. Hierarquia OSPF

Durante a bancada, observe que o EIGRP opera em um **domínio plano por Autonomous System (`AS 100`)**, sem divisões nativas em *Area 0* ou áreas periféricas como no OSPF. Por esse motivo, a contenção de escopo, a restrição de prefixos (`distribute-list`), a sumarização (`summary-address`) e o isolamento de borda (`eigrp stub`) são aplicados explicitamente nos pontos de controle da topologia.

## 4. Inspeção de Pacotes com Wireshark

Realize capturas no **Wireshark** diretamente nos enlaces monitorados do **EVE-NG** durante as etapas de ajuste de métrica, ativação de `variance` e aplicação de `distribute-list`:

1. **Onde capturar:**
   * **Captura 1 — Enlace `R01`–`R02` (`Gi0/1`) e `R01`–`R03` (`Gi0/2`):** Durante a alteração de `delay`, configuração de `offset-list` e ativação de `variance`.
   * **Captura 2 — Enlace `R01`–`R03` (`Gi0/2`) ou `R02`–`R04`:** No momento em que o comando `distribute-list prefix ... in|out` é aplicado ou removido.
2. **Filtros de exibição recomendados no Wireshark:**
   * `eigrp` — Filtra todos os pacotes do protocolo EIGRP (Hello, Update, Query, Reply, ACK).
   * `eigrp.opcode == 1` — Isola mensagens **EIGRP Update** propagadas após mudanças de métrica ou políticas de filtragem.
   * `ip.addr == 10.44.3.0` ou `eigrp` — Permite conferir a presença ou supressão de anúncios referentes às redes `10.44.1.0/24` a `10.44.3.0/24` nos pacotes *Update* e *Withdraw* trocados entre os vizinhos.

## 5. Checklist de Validação e Critérios de Aceitação

* [ ] Adjacências EIGRP (`ENCOR_LAB`, `AS 100`) estabelecidas e estáveis entre `R01`, `R02`, `R03` e `R04`.
* [ ] Ajuste de `delay` (e `offset-list` em `topology base`) aplicado sem necessidade de alterar `bandwidth` nas interfaces físicas.
* [ ] Cálculo manual conferido: $\text{Métrica}_{\text{RIB}} = \text{Wide Metric} / 128$ (`show eigrp address-family ipv4 topology` vs. `show ip route`).
* [ ] UCMP validado com `variance`: apenas caminhos que atendem a $\text{RD} < \text{FD}$ e $\text{Métrica} < \text{FD} \times \text{variance}$ entram na *RIB* com `traffic share count` proporcionalmente inverso à métrica.
* [ ] Regra de filtragem aplicada com `distribute-list` e *Prefix-List* em `topology base` controlando os prefixos `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24` sem derrubar a vizinhança.
* [ ] Capturas salvas no Wireshark evidenciando os pacotes *EIGRP Update* antes e depois das alterações de métrica e filtragem.