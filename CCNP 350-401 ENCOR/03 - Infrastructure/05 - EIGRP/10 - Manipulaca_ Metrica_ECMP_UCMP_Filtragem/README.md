# Laboratório Prático EIGRP Named Mode: Manipulação de Métrica, ECMP/UCMP e Filtragem de Rotas

- [Laboratório Prático EIGRP Named Mode: Manipulação de Métrica, ECMP/UCMP e Filtragem de Rotas](#laboratório-prático-eigrp-named-mode-manipulação-de-métrica-ecmpucmp-e-filtragem-de-rotas)
  - [🎯 Objetivo e Escopo Operacional](#-objetivo-e-escopo-operacional)
  - [Topologia da Bancada no EVE-NG (`R01`–`R04`)](#topologia-da-bancada-no-eve-ng-r01r04)
    - [Tabela de Cabeamento e Endereçamento IP](#tabela-de-cabeamento-e-endereçamento-ip)
  - [1. Baseline Operacional e EIGRP Named Mode](#1-baseline-operacional-e-eigrp-named-mode)
    - [Comandos de verificação de linha de base em R01](#comandos-de-verificação-de-linha-de-base-em-r01)
  - [2. Manipulação de Métrica, Wide Metrics vs. RIB e ECMP/UCMP (`variance`)](#2-manipulação-de-métrica-wide-metrics-vs-rib-e-ecmpucmp-variance)
    - [Ajuste de `delay` vs. `bandwidth` e `offset-list`](#ajuste-de-delay-vs-bandwidth-e-offset-list)
      - [Antes do ajuste de `delay` em `GigabitEthernet2`](#antes-do-ajuste-de-delay-em-gigabitethernet2)
      - [Aplicação do `delay 100` em `GigabitEthernet2`](#aplicação-do-delay-100-em-gigabitethernet2)
      - [Depois do ajuste de `delay` em `GigabitEthernet2`](#depois-do-ajuste-de-delay-em-gigabitethernet2)
    - [Por que o caminho via `R03` (`10.13.0.2` / `GigabitEthernet2`) não recebe tráfego](#por-que-o-caminho-via-r03-101302--gigabitethernet2-não-recebe-tráfego)
    - [Medição da Wide Metric (64 bits) vs. Métrica na RIB (`rib-scale 128`)](#medição-da-wide-metric-64-bits-vs-métrica-na-rib-rib-scale-128)
    - [Ativação de `variance`, *Feasibility Condition* e `traffic share count`](#ativação-de-variance-feasibility-condition-e-traffic-share-count)
  - [3. Filtragem de Prefixos (`distribute-list` e Prefix-List) nas Redes `10.44.1.0/24`–`10.44.3.0/24`](#3-filtragem-de-prefixos-distribute-list-e-prefix-list-nas-redes-1044102410443024)
    - [Controle de Entrada (`in`) e Saída (`out`) em `topology base`](#controle-de-entrada-in-e-saída-out-em-topology-base)
    - [Comportamento em Domínio Plano EIGRP vs. Hierarquia OSPF](#comportamento-em-domínio-plano-eigrp-vs-hierarquia-ospf)
  - [4. Inspeção de Pacotes com Wireshark](#4-inspeção-de-pacotes-com-wireshark)
  - [5. Checklist de Validação e Critérios de Aceitação](#5-checklist-de-validação-e-critérios-de-aceitação)

## 🎯 Objetivo e Escopo Operacional

Este laboratório valida em ambiente multi-roteador no **EVE-NG** (`R01`, `R02`, `R03` e `R04`) a engenharia de métricas e o controle de encaminhamento no **EIGRP Named Mode** (processo `ENCOR_LAB`, `autonomous-system 100`, `address-family ipv4 unicast`), alinhado ao tópico **3.2.a** do **CCNP ENCOR 350-401**.

A execução comprova de forma mensurável dois pilares críticos em redes de produção:

1. **Manipulação de Métrica e ECMP/UCMP:** Ajuste de `delay` nas interfaces, leitura comparativa entre a **Wide Metric** de 64 bits na *Topology Table* e a métrica escalonada na *RIB* (`metric rib-scale`, padrão `128`), além da ativação de `variance` sob a restrição $\text{RD} < \text{FD}$ para observar a distribuição desigual (`traffic share count`).
2. **Filtragem de Prefixos:** Aplicação de `distribute-list` referenciando *IP Prefix-List* dentro de `topology base` para controlar a seleção de caminhos e o anúncio seletivo das sub-redes `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`.

## Topologia da Bancada no EVE-NG (`R01`–`R04`)

A topologia conta com quatro roteadores interligados por enlaces ponto a ponto redundantes que permitem caminhos de custo igual e desigual entre `R01` (ponto de origem e análise de balanceamento/filtragem) e os prefixos de destino hospedados em `R04` (`10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`).

```mermaid
flowchart LR
    R01["R01<br/>(Origem / UCMP & Filtro)"]
    R02["R02<br/>(Caminho Superior)"]
    R03["R03<br/>(Caminho Alternativo)"]
    R04["R04<br/>(Origem Prefixos 10.44.1-3.0/24)"]

    R01 -- "Gi0/1 ↔ Gi0/1<br/>10.12.0.0/30 (Caminho</br> Primário)" --> R02
    R01 -- "Gi0/2 ↔ Gi0/1<br/>10.13.0.0/30 (Delay</br> Ajustável / UCMP)" --> R03
    R02 -- "Gi0/2 ↔ Gi0/1<br/>10.24.0.0/30" --> R04
    R03 -- "Gi0/2 ↔ Gi0/2<br/>10.34.0.0/30" --> R04

    subgraph PREFIXOS_R04 ["Interfaces Loopback em R04"]
        P1["Lo1: 10.44.1.1/24"]
        P2["Lo2: 10.44.2.1/24"]
        P3["Lo3: 10.44.3.1/24"]
    end

    R04 --- PREFIXOS_R04

    style R01 fill:#cce5ff,color:#004085,stroke:#b8daff
    style R04 fill:#d4edda,color:#155724,stroke:#c3e6cb
```

### Tabela de Cabeamento e Endereçamento IP

Para que todos os comandos deste roteiro funcionem exatamente como documentados, conecte os nós no **EVE-NG** seguindo rigorosamente o mapeamento ponta a ponto abaixo:

| Enlace                     | Roteador A | Interface A          | IP / Máscara A | Roteador B | Interface B          | IP / Máscara B | Sub-rede       |
| :---                       | :---       | :---                 | :---           | :---       | :---                 | :---           | :---           |
| **Link 1 (Primário)**      | `R01`      | `GigabitEthernet0/1` | `10.12.0.1/30` | `R02`      | `GigabitEthernet0/1` | `10.12.0.2/30` | `10.12.0.0/30` |
| **Link 2 (Alternativo)**   | `R01`      | `GigabitEthernet0/2` | `10.13.0.1/30` | `R03`      | `GigabitEthernet0/1` | `10.13.0.2/30` | `10.13.0.0/30` |
| **Link 3 (Backbone Sup.)** | `R02`      | `GigabitEthernet0/2` | `10.24.0.1/30` | `R04`      | `GigabitEthernet0/1` | `10.24.0.2/30` | `10.24.0.0/30` |
| **Link 4 (Backbone Inf.)** | `R03`      | `GigabitEthernet0/2` | `10.34.0.1/30` | `R04`      | `GigabitEthernet0/2` | `10.34.0.2/30` | `10.34.0.0/30` |
| **Destino 1 (`R04`)**      | `R04`      | `Loopback1`          | `10.44.1.1/24` | —          | —                    | —              | `10.44.1.0/24` |
| **Destino 2 (`R04`)**      | `R04`      | `Loopback2`          | `10.44.2.1/24` | —          | —                    | —              | `10.44.2.0/24` |
| **Destino 3 (`R04`)**      | `R04`      | `Loopback3`          | `10.44.3.1/24` | —          | —                    | —              | `10.44.3.0/24` |

![TOPOLOGIA_LAB_EIGRP](./Imagens/01.png)

## 1. Baseline Operacional e EIGRP Named Mode

Configure o endereçamento conforme a tabela de cabeamento e estabeleça o processo EIGRP em *Named Mode* (`ENCOR_LAB`, `AS 100`) em todos os roteadores, validando que as adjacências estão ativas e que os prefixos `10.44.1.0/24` a `10.44.3.0/24` são aprendidos em `R01`.

- **R01**

```iosxe
ena
conf t
hostname R01
!
interface GigabitEthernet1
 ip address 10.12.0.1 255.255.255.252
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet2
 ip address 10.13.0.1 255.255.255.252
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet3
 no ip address
 shutdown
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet4
 no ip address
 shutdown
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
!
router eigrp ENCOR_LAB
 !
 address-family ipv4 unicast autonomous-system 100
 eigrp router-id 1.1.1.1
  !
  topology base
  exit-af-topology
  network 10.12.0.0 0.0.0.3
  network 10.13.0.0 0.0.0.3
 exit-address-family
end
wr
```

- **R02**

```iosxe
ena
conf t
hostname r02
!
interface GigabitEthernet1
 ip address 10.12.0.2 255.255.255.252
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet2
 ip address 10.24.0.1 255.255.255.252
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet3
 no ip address
 shutdown
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet4
 no ip address
 shutdown
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
!
router eigrp ENCOR_LAB
 !
 address-family ipv4 unicast autonomous-system 100
 eigrp router-id 2.2.2.2
  !
  topology base
  exit-af-topology
  network 10.12.0.0 0.0.0.3
  network 10.24.0.0 0.0.0.3
 exit-address-family
end
wr
```

- **R03**

```iosxe
ena
conf t
hostname R03
interface GigabitEthernet1
 ip address 10.13.0.2 255.255.255.252
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet2
 ip address 10.34.0.1 255.255.255.252
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet3
 no ip address
 shutdown
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet4
 no ip address
 shutdown
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
!
router eigrp ENCOR_LAB
 !
 address-family ipv4 unicast autonomous-system 100
 eigrp router-id 3.3.3.3
  !
  topology base
  exit-af-topology
  network 10.13.0.0 0.0.0.3
  network 10.34.0.0 0.0.0.3
 exit-address-family
end
wr
```

- **R04**

```iosxe
ena
conf t
hostname R04
interface Loopback1
 ip address 10.44.1.1 255.255.255.0
 no shutdown
!
interface Loopback2
 ip address 10.44.2.1 255.255.255.0
 no shutdown
!
interface Loopback3
 ip address 10.44.3.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet1
 ip address 10.24.0.2 255.255.255.252
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet2
 ip address 10.34.0.2 255.255.255.252
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet3
 no ip address
 shutdown
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
interface GigabitEthernet4
 no ip address
 shutdown
 negotiation auto
 no mop enabled
 no mop sysid
 no shutdown
!
!
router eigrp ENCOR_LAB
 !
 address-family ipv4 unicast autonomous-system 100
 eigrp router-id 4.4.4.4
  !
  topology base
  exit-af-topology
  network 10.24.0.0 0.0.0.3
  network 10.34.0.0 0.0.0.3
  network 10.44.1.0 0.0.0.255
  network 10.44.2.0 0.0.0.255
  network 10.44.3.0 0.0.0.255
 exit-address-family
end
wr
```

### Comandos de verificação de linha de base em R01

- **`show eigrp address-family ipv4 neighbors`**
- **`show eigrp address-family ipv4 topology`**
- **`show ip route eigrp`**

```iosxe
R01#show eigrp address-family ipv4 neighbors
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   10.13.0.2               Gi2                      14 00:03:17    3   100  0  7
0   10.12.0.2               Gi1                      14 00:03:57    3   100  0  7
R01#

R01#show eigrp address-family ipv4 topology
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.34.0.0/30, 1 successors, FD is 1966080
        via 10.13.0.2 (1966080/1310720), GigabitEthernet2
P 10.44.3.0/24, 2 successors, FD is 2048000
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.13.0.0/30, 1 successors, FD is 1310720
        via Connected, GigabitEthernet2
P 10.44.2.0/24, 2 successors, FD is 2048000
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.24.0.0/30, 1 successors, FD is 1966080
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
P 10.12.0.0/30, 1 successors, FD is 1310720
        via Connected, GigabitEthernet1
P 10.44.1.0/24, 2 successors, FD is 2048000
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2

R01#


R01#show ip route eigrp
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 9 subnets, 3 masks
D        10.24.0.0/30 [90/15360] via 10.12.0.2, 00:04:55, GigabitEthernet1
D        10.34.0.0/30 [90/15360] via 10.13.0.2, 00:04:55, GigabitEthernet2
D        10.44.1.0/24 [90/16000] via 10.13.0.2, 00:04:55, GigabitEthernet2
                      [90/16000] via 10.12.0.2, 00:04:55, GigabitEthernet1
D        10.44.2.0/24 [90/16000] via 10.13.0.2, 00:04:55, GigabitEthernet2
                      [90/16000] via 10.12.0.2, 00:04:55, GigabitEthernet1
D        10.44.3.0/24 [90/16000] via 10.13.0.2, 00:04:55, GigabitEthernet2
                      [90/16000] via 10.12.0.2, 00:04:55, GigabitEthernet1
R01#
```

Na saída de `show ip route eigrp` em `R01`, os prefixos de destino das *Loopbacks* (`10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`) já possuem **dois caminhos** instalados na RIB com a mesma distância administrativa (`90`) e a mesma métrica (`16000`): um via `10.13.0.2` (`GigabitEthernet2`, passando por `R03`) e outro via `10.12.0.2` (`GigabitEthernet1`, passando por `R02`). Como as métricas são iguais, o EIGRP está realizando **balanceamento de carga igual (ECMP)** entre os dois caminhos. A partir desse ponto limpo, vamos manipular os parâmetros de métrica (como `delay` e `offset-list`) e a `variance` para demonstrar o comportamento de **ECMP** e **UCMP**.

## 2. Manipulação de Métrica, Wide Metrics vs. RIB e ECMP/UCMP (`variance`)

### Ajuste de `delay` vs. `bandwidth` e `offset-list`

Em enlaces de produção, priorize o ajuste de `delay` na interface em vez de `bandwidth` para modificar o custo EIGRP sem alterar políticas de QoS, NetFlow ou contadores baseados na largura de banda nominal da interface. Para ajustes direcionados a prefixos específicos sem alterar o *delay* global do enlace, utilize `offset-list` sob `topology base`.

Como `R01 GigabitEthernet2` conecta diretamente a `R03 GigabitEthernet1` (`10.13.0.0/30`), o ajuste abaixo aumenta o custo do caminho inferior via `R03`:

#### Antes do ajuste de `delay` em `GigabitEthernet2`

Com os dois caminhos simétricos, os prefixos das *Loopbacks* (`10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`) possuem **2 Successors** com métrica composta `(2048000/1392640)` e `FD is 2048000` (`RIB is 16000`):

```iosxe
R01#show ip eigrp topology 10.44.1.0 255.255.255.0
EIGRP-IPv4 VR(ENCOR_LAB) Topology Entry for AS(100)/ID(1.1.1.1) for 10.44.1.0/24
  State is Passive, Query origin flag is 1, 2 Successor(s), FD is 2048000, RIB is 16000
  Descriptor Blocks:
  10.12.0.2 (GigabitEthernet1), from 10.12.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4

R01#show ip eigrp topology all-links sorted
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(1.1.1.1)
'Not printing routes in active state.'

Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.34.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.13.0.2 (1966080/1310720), GigabitEthernet2
        via 10.12.0.2 (2621440/1966080), GigabitEthernet1
P 10.44.3.0/24, 2 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.13.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet2
P 10.44.2.0/24, 2 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.24.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
        via 10.13.0.2 (2621440/1966080), GigabitEthernet2
P 10.12.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet1
P 10.44.1.0/24, 2 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
```

#### Aplicação do `delay 100` em `GigabitEthernet2`

```iosxe
! --- Ajuste de delay na interface de saída para R03 (unidade: dezenas de microssegundos) ---
R01(config)# interface GigabitEthernet2
R01(config-if)# delay 100
R01(config-if)# exit
```

#### Depois do ajuste de `delay` em `GigabitEthernet2`

```iosxe
R01#show ip eigrp topology 10.44.1.0 255.255.255.0
EIGRP-IPv4 VR(ENCOR_LAB) Topology Entry for AS(100)/ID(1.1.1.1) for 10.44.1.0/24
  State is Passive, Query origin flag is 1, 1 Successor(s), FD is 2048000, RIB is 16000
  Descriptor Blocks:
  10.12.0.2 (GigabitEthernet1), from 10.12.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (66928640/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 1011250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4

R01#show ip eigrp topology all-links sorted
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(1.1.1.1)
'Not printing routes in active state.'

Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.34.0.0/30, 1 successors, FD is 2621440
      Number of secondary paths: 0,
        via 10.13.0.2 (66846720/1310720), GigabitEthernet2
        via 10.12.0.2 (2621440/1966080), GigabitEthernet1
P 10.44.3.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (66928640/1392640), GigabitEthernet2
P 10.13.0.0/30, 1 successors, FD is 66191360
      Number of secondary paths: 0,
        via Connected, GigabitEthernet2
        via 10.12.0.2 (3276800/2621440), GigabitEthernet1
P 10.44.2.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (66928640/1392640), GigabitEthernet2
P 10.24.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
        via 10.13.0.2 (67502080/1966080), GigabitEthernet2
P 10.12.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet1
P 10.44.1.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (66928640/1392640), GigabitEthernet2
```

**O que mudou após `delay 100` em `GigabitEthernet2`:**

- Os prefixos `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24` passam de **2 Successors** para **1 Successor** (`10.12.0.2` via `GigabitEthernet1`), mantendo `FD is 2048000` (`RIB is 16000`).
- O caminho via `10.13.0.2` (`GigabitEthernet2`) salta de `(2048000/1392640)` para `(66928640/1392640)`, com o *Total delay* subindo de `21250000` para `1011250000` picosegundos.
- Repare que o **RD** (`1392640`) anunciado por `10.13.0.2` continua menor que o **FD** (`2048000`), mas `Number of secondary paths: 0` indica que esse caminho não foi classificado como *Feasible Successor* (ou a métrica de `66928640` está bem acima de `2048000`, exigindo um `variance` maior — como `variance 33`, já que $66928640 / 2048000 \approx 32{,}68$ — caso você queira incluí-lo em UCMP sem reduzir o *delay*).
- O prefixo `10.13.0.0/30` (conectado na `GigabitEthernet2`) passa a ter métrica `66191360` e perde o posto de melhor caminho para `10.12.0.2` (`3276800`), enquanto `10.34.0.0/30` passa a ter `FD is 2621440` via `10.12.0.2`.

Antes de aplicarmos a offset-list, vamos verificar os valores atuais de Feasible Distance (FD), Reported Distance (RD) e a métrica composta da rota na Topology Table (incluindo all-links para visualizar o caminho secundário via GigabitEthernet2 / 10.13.0.2) e na RIB do R01:

- **`show ip eigrp topology 10.44.1.0 255.255.255.0`**
- **`show ip eigrp topology all-links sorted`**
- **`show ip route 10.44.1.0 255.255.255.0`**

O que observar antes e depois da configuração:

- Na Topology Table (show ip eigrp topology e all-links): Observe a Wide Metric composta do caminho via 10.13.0.2 (GigabitEthernet2), o valor de Reported Distance (RD) anunciado por R03 e se o caminho permanece elegível como Feasible Successor (RD<FDRD<FD). Como o caminho principal (Successor) está via 10.12.0.2 (GigabitEthernet1), o comando show ip eigrp topology all-links permite inspecionar diretamente o descritor da interface GigabitEthernet2 (10.13.0.2) mesmo quando ele não está promovido a Feasible Successor.
- Na RIB (show ip route): Verifique o next-hop ativo instalado na tabela de roteamento e a métrica escalonada de 32 bits (resultado da divisão da Wide Metric pelo metric rib-scale padrão de 128).
- Seletividade da ACL: Confirme também um prefixo fora da ACL_REDES_10_44 (como 10.34.0.0/30) para validar que apenas os prefixos permitidos na ACL recebem o incremento de 256000.

```iosxe
R01#show ip eigrp topology 10.44.1.0 255.255.255.0
EIGRP-IPv4 VR(ENCOR_LAB) Topology Entry for AS(100)/ID(10.13.0.1) for 10.44.1.0/24
  State is Passive, Query origin flag is 1, 1 Successor(s), FD is 2048000, RIB is 16000
  Descriptor Blocks:
  10.12.0.2 (GigabitEthernet1), from 10.12.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 10.44.3.1
R01#

R01#show ip eigrp topology all-links sorted
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(10.13.0.1)
'Not printing routes in active state.'

Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.34.0.0/24, 1 successors, FD is 2621440
      Number of secondary paths: 0,
        via 10.12.0.2 (2621440/1966080), GigabitEthernet1
P 10.34.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.13.0.2 (66846720/1310720), GigabitEthernet2
P 10.44.3.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
P 10.13.0.0/30, 1 successors, FD is 66191360
      Number of secondary paths: 0,
        via Connected, GigabitEthernet2
P 10.44.2.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
P 10.24.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
P 10.12.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet1
P 10.44.1.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1


R01#show ip route 10.44.1.0 255.255.255.0
Routing entry for 10.44.1.0/24
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.12.0.2 on GigabitEthernet1, 03:03:24 ago
  Routing Descriptor Blocks:
  * 10.12.0.2, from 10.12.0.2, 03:03:24 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
R01#
```

Pelas saídas dos comandos podemos notar que o caminho principal (Successor) via 10.12.0.2 (GigabitEthernet1) apresenta os seguintes valores de referência:

- **1 Successor(s), FD is 2048000 (Wide Metric na Topology Table)**
- **metric 16000 (métrica escalonada na RIB: 2048000/128=160002048000/128=16000)**

Agora vamos aplicar a `offset-list` na entrada da interface `GigabitEthernet2` (`10.13.0.2`) e, em seguida, inspecionar a diferença específica no caminho aprendido por `GigabitEthernet2`:

```iosxe
! --- Exemplo de offset-list seletivo sob topology base ---
R01(config)# ip access-list standard ACL_REDES_10_44
R01(config-std-nacl)# permit 10.44.1.0 0.0.0.255
R01(config-std-nacl)# permit 10.44.2.0 0.0.0.255
R01(config-std-nacl)# permit 10.44.3.0 0.0.0.255
R01(config-std-nacl)# exit

R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# topology base
R01(config-router-af-topology)# offset-list ACL_REDES_10_44 in 256000 GigabitEthernet2
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

Ao terminarmos a configuração iremos receber o seguinte log:

```text
*Dec 14 11:26:02.978: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.13.0.2 (GigabitEthernet2) is resync: intf route configuration changed
```

Isso quer dizer que o EIGRP precisa ressincronizar na interface `GigabitEthernet2` para reavaliar os prefixos recebidos por ela com o incremento da `offset-list`.

Para visualizar diretamente a alteração de métrica no caminho que entra pela interface `GigabitEthernet2` (`10.13.0.2`), execute `show ip eigrp topology all-links sorted` após o *resync* e compare com o estado anterior (quando o caminho via `10.13.0.2` tinha métrica composta `66928640/1392640` para as redes `10.44.x.0/24` após o `delay 100`):

- **`show ip eigrp topology all-links sorted`**

```iosxe
R01#show ip eigrp topology all-links sorted
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(1.1.1.1)
'Not printing routes in active state.'

Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.34.0.0/30, 1 successors, FD is 2621440
      Number of secondary paths: 0,
        via 10.12.0.2 (2621440/1966080), GigabitEthernet1
        via 10.13.0.2 (66846720/1310720), GigabitEthernet2
P 10.44.3.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (67184640/1648640), GigabitEthernet2
P 10.13.0.0/30, 1 successors, FD is 66191360
      Number of secondary paths: 0,
        via Connected, GigabitEthernet2
        via 10.12.0.2 (3276800/2621440), GigabitEthernet1
P 10.44.2.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (67184640/1648640), GigabitEthernet2
P 10.24.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
        via 10.13.0.2 (67502080/1966080), GigabitEthernet2
P 10.12.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet1
P 10.44.1.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (67184640/1648640), GigabitEthernet2

R01#
```

**O que validar na saída de `show ip eigrp topology all-links sorted`:**

- Confirme nos prefixos `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24` que o caminho via `10.13.0.2` (`GigabitEthernet2`) recebeu o acréscimo de `+256000` na métrica composta em relação ao valor anterior (`66928640` → `67184640`, mantendo o *RD* anunciado em `1392640`), enquanto o caminho via `10.12.0.2` (`GigabitEthernet1`) segue com `(2048000/1392640)` e `FD is 2048000`.
- Verifique no prefixo `10.34.0.0/30` que a entrada via `10.13.0.2` (`GigabitEthernet2`) permanece com `(66846720/1310720)` devido ao `delay 100` na interface, sem o incremento de `256000`, já que `10.34.0.0/30` não casa com a `ACL_REDES_10_44`.
- Observe como o `offset-list` atua seletivamente sobre os prefixos da `ACL_REDES_10_44` recebidos na entrada de `GigabitEthernet2`, somando `+256000` à métrica daquele caminho.

Quando existem **dois caminhos para o mesmo destino**, o aumento da métrica em um deles determina **qual rota assume como caminho principal (*Successor*, instalado na RIB)** e **qual permanece como alternativa/backup** — definindo se o caminho secundário atende à condição de viabilidade ($\text{RD} < \text{FD}$) para ser **Feasible Successor** (convergência instantânea) ou se fica apenas como rota alternativa sem elegibilidade imediata. Na engenharia de tráfego, esse incremento também pode ser usado para **excluir um caminho do balanceamento desigual (UCMP)** ao elevar sua métrica acima do teto `FD x variance`.

**O que realmente mudou na saída:** nos prefixos `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`, o caminho via `10.13.0.2` (`GigabitEthernet2`) passou de `(66928640/1392640)` para `(67184640/1648640)` — recebendo o incremento de `+256000` (`66928640 + 256000 = 67184640`) e elevando também o *RD* reportado para `1648640`, sem alterar o *Successor* (`10.12.0.2` / `GigabitEthernet1` com `FD is 2048000`) nem afetar rotas fora da ACL, como `10.34.0.0/30`.

Os pacotes saindo de `R01` para `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24` vão escolher **100% o caminho via `R02` (`10.12.0.2` pela `GigabitEthernet1`)**, que tem métrica `2048000` (`RIB 16000`).

### Por que o caminho via `R03` (`10.13.0.2` / `GigabitEthernet2`) não recebe tráfego

- **Não é *Successor*:** A métrica dele subiu para `67184640`, bem acima do *Successor* (`2048000`).
- **Não entra em UCMP com `variance 3`:** O teto permitido com `variance 3` é $2048000 \times 3 = 6144000$, e `67184640` passa longe disso.
- **Fica só de backup/contingência:** Continua na *Topology Table* (`Number of secondary paths: 0`), mas só passaria a levar tráfego se o caminho via `R02` caísse ou se você reduzisse o custo via `R03` / aumentasse a `variance` para cobrir a diferença.

### Medição da Wide Metric (64 bits) vs. Métrica na RIB (`rib-scale 128`)

No **EIGRP Named Mode**, a *Topology Table* exibe a **Wide Metric** de 64 bits (calculada com fator `65536` e atraso em picossegundos), enquanto a *RIB* apresenta o valor escalonado por `metric rib-scale` (padrão `128`):

$$\text{Métrica}_{\text{RIB}} = \frac{\text{Wide Metric}}{\text{rib-scale}} \quad (\text{padrão: } \text{rib-scale} = 128)$$

Registre na tabela abaixo os valores coletados para o prefixo `10.44.1.0/24` em `R01`:

| Caminho / Interface em `R01`              | Wide Metric na Topology Table | `rib-scale` Ativo | Métrica Esperada na RIB ($\text{Wide Metric} / 128$) | Métrica Observada em `show ip route` |
| :---                                      | :---                          | :---              | :---                                                 | :---                                 |
| Caminho via `R02` (`Gi0/1` → `10.12.0.2`) |                               | `128`             |                                                      |                                      |
| Caminho via `R03` (`Gi0/2` → `10.13.0.2`) |                               | `128`             |                                                      |                                      |

<details>
<summary>Ver resposta / valores coletados para 10.44.1.0/24</summary>

| Caminho / Interface em `R01`              | Wide Metric na Topology Table   | `rib-scale` Ativo | Métrica Esperada na RIB ($\text{Wide Metric} / 128$) | Métrica Observada em `show ip route` |
| :---                                      | :---                            | :---              | :---                                                 | :---                                 |
| Caminho via `R02` (`Gi0/1` → `10.12.0.2`) | `2048000`                       | `128`             | `16000`                                              | `16000`                              |
| Caminho via `R03` (`Gi0/2` → `10.13.0.2`) | *Sem entrada p/ `10.44.1.0/24`* | `128`             | —                                                    | —                                    |

Cálculo de conferência para o caminho via `R02`: $2048000 / 128 = 16000$.

**Comandos de verificação em R01**  

- **`show ip eigrp topology 10.44.1.0 255.255.255.0`**
- **`show ip eigrp topology all-links sorted`**
- **`show ip route 10.44.1.0 255.255.255.0`**
- **`show running-config | section router eigrp ENCOR_LAB`**

Onde ler cada dado que vai para a tabela

- **Wide Metric na Topology Table:** Olhe o campo FD is <valor> ou o primeiro número de Composite metric is (<Wide_Metric>/<RD>) no show ip eigrp topology ... (no seu exemplo anterior, 2048000 para 10.44.1.0/24 via 10.12.0.2).
- **rib-scale ativo**: No EIGRP Named Mode, o padrão é 128 a menos que você tenha configurado metric rib-scale <valor> dentro de topology base — você confirma isso no show running-config | section router eigrp ENCOR_LAB (se não aparecer linha metric rib-scale, continua em 128).
- **Métrica esperada na RIB:** Calcule $\text{Wide Metric} / 128$ (ex.: $2048000 / 128 = 16000$).
- **Métrica observada em show ip route**: Olhe a linha Known via "eigrp 100", distance 90, metric <valor> ou Route metric is <valor> (no seu exemplo, 16000).

```iosxe
R01#show ip eigrp topology 10.44.1.0 255.255.255.0
EIGRP-IPv4 VR(ENCOR_LAB) Topology Entry for AS(100)/ID(1.1.1.1) for 10.44.1.0/24
  State is Passive, Query origin flag is 1, 2 Successor(s), FD is 2048000, RIB is 16000
  Descriptor Blocks:
  10.12.0.2 (GigabitEthernet1), from 10.12.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
R01#


R01#show ip eigrp topology all-links sorted
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(1.1.1.1)
'Not printing routes in active state.'

Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.34.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.13.0.2 (1966080/1310720), GigabitEthernet2
        via 10.12.0.2 (2621440/1966080), GigabitEthernet1
P 10.44.3.0/24, 2 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.13.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet2
P 10.44.2.0/24, 2 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.24.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
        via 10.13.0.2 (2621440/1966080), GigabitEthernet2
P 10.12.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet1
P 10.44.1.0/24, 2 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2

R01#

R01#show ip route 10.44.1.0 255.255.255.0
Routing entry for 10.44.1.0/24
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.13.0.2 on GigabitEthernet2, 00:06:04 ago
  Routing Descriptor Blocks:
    10.13.0.2, from 10.13.0.2, 00:06:04 ago, via GigabitEthernet2
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
  * 10.12.0.2, from 10.12.0.2, 00:06:04 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
R01#


R01#show running-config | section router eigrp ENCOR_LAB
router eigrp ENCOR_LAB
 !
 address-family ipv4 unicast autonomous-system 100
  !
  topology base
  exit-af-topology
  network 10.12.0.0 0.0.0.3
  network 10.13.0.0 0.0.0.3
  eigrp router-id 1.1.1.1
 exit-address-family
R01#
```

</details>

### Ativação de `variance`, *Feasibility Condition* e `traffic share count`

Para que um caminho alternativo entre na *RIB* em balanceamento desigual (**UCMP**), duas regras devem ser satisfeitas simultaneamente:

1. **Condição de Viabilidade:** $\text{RD}_{\text{alternativo}} < \text{FD}_{\text{Successor}}$ (evita loops de roteamento).
2. **Limite de Variância:** $\text{Métrica}_{\text{alternativo}} < \text{FD}_{\text{Successor}} \times \text{variance}$.

```mermaid
flowchart TD
    A["Rota Candidata em R01<br/>(ex.: 10.44.1.0/24 via R03 Gi2)"] --> B{"RD < FD do Successor?"}
    B -- Não --> C["Rejeitada do UCMP<br/>(Não é Feasible Successor)"]
    B -- Sim --> D{"Métrica Total < FD × variance?"}
    D -- Não --> E["Fica apenas como Feasible Successor<br/>(Backup sem tráfego ativo)"]
    D -- Sim --> F["Instalada na RIB com UCMP<br/>Traffic Share inverso à métrica"]

    style C fill:#f8d7da,color:#721c24,stroke:#f5c6cb
    style E fill:#fff3cd,color:#856404,stroke:#ffeeba
    style F fill:#d4edda,color:#155724,stroke:#c3e6cb
```

```iosxe
! --- Validação de Successor, Feasible Successor e Traffic Share Count ---
R01# show eigrp address-family ipv4 topology 10.44.1.0 255.255.255.0
R01# show ip route 10.44.1.0
```

Vamos vericficar antes de aplicar as configurações.

```iosxe
R01#show eigrp address-family ipv4 topology 10.44.1.0 255.255.255.0
EIGRP-IPv4 VR(ENCOR_LAB) Topology Entry for AS(100)/ID(1.1.1.1) for 10.44.1.0/24
  State is Passive, Query origin flag is 1, 2 Successor(s), FD is 2048000, RIB is 16000
  Descriptor Blocks:
  10.12.0.2 (GigabitEthernet1), from 10.12.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
R01#


R01#show ip route 10.44.1.0
Routing entry for 10.44.1.0/24
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.13.0.2 on GigabitEthernet2, 00:11:45 ago
  Routing Descriptor Blocks:
    10.13.0.2, from 10.13.0.2, 00:11:45 ago, via GigabitEthernet2
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
  * 10.12.0.2, from 10.12.0.2, 00:11:45 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
R01#
```

Aqui podemos observar:

- **Condição de Viabilidade (*Feasibility Condition*):** Na saída atual da *Topology Table* para `10.44.1.0/24`, existem `2 Successor(s)` com `FD is 2048000` (`RIB is 16000`): um via `10.12.0.2` (`GigabitEthernet1`) e outro via `10.13.0.2` (`GigabitEthernet2`), ambos com métrica composta `(2048000/1392640)`. Como os dois caminhos já são *Successors* empatados em métrica, não há caminho alternativo com custo maior para avaliar $\text{RD}_{\text{alternativo}} < \text{FD}_{\text{Successor}}$ no estado atual.
- ***Traffic share count*:** Na saída do `show ip route 10.44.1.0`, ambos os caminhos (`10.13.0.2` via `GigabitEthernet2` e `10.12.0.2` via `GigabitEthernet1`) estão instalados na *RIB* com `Route metric is 16000, traffic share count is 1`, caracterizando balanceamento igualitário (**ECMP**), e não **UCMP**.

Agora vamos aplicar as configurações de **UCMP**:

```iosxe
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

Vamos analisar novamente:

```iosxe
R01#show eigrp address-family ipv4 topology 10.44.1.0 255.255.255.0
EIGRP-IPv4 VR(ENCOR_LAB) Topology Entry for AS(100)/ID(1.1.1.1) for 10.44.1.0/24
  State is Passive, Query origin flag is 1, 2 Successor(s), FD is 2048000, RIB is 16000
  Descriptor Blocks:
  10.12.0.2 (GigabitEthernet1), from 10.12.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
R01#

R01#show ip route 10.44.1.0
Routing entry for 10.44.1.0/24
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.13.0.2 on GigabitEthernet2, 00:01:07 ago
  Routing Descriptor Blocks:
    10.13.0.2, from 10.13.0.2, 00:01:07 ago, via GigabitEthernet2
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
  * 10.12.0.2, from 10.12.0.2, 00:01:07 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
R01#
```

Não houve alteração na saída para `10.44.1.0/24` após aplicar `variance 3`, `traffic-share balanced` e `maximum-paths 4`: continuam existindo **2 caminhos** na *Topology Table* (`2 Successor(s)`, `FD is 2048000`, `RIB is 16000`), tanto via `10.12.0.2` (`GigabitEthernet1`) quanto via `10.13.0.2` (`GigabitEthernet2`), ambos com métrica composta `(2048000/1392640)`. Na *RIB*, ambos permanecem instalados com `Route metric is 16000` e `traffic share count is 1`, mantendo o balanceamento igualitário (**ECMP**). Como os dois caminhos já empatam na menor métrica (não há um caminho alternativo com custo superior elegível para testar o teto de `variance`), o `traffic share count` não muda em relação ao cenário base.

**O que olhar ao testar UCMP:**

- **Na *Topology Table* (`show ip eigrp topology all-links sorted`):** Verifique se há um *Successor* com métrica menor e ao menos um caminho alternativo com métrica maior que satisfaça $\text{RD}_{\text{alternativo}} < \text{FD}_{\text{Successor}}$ e $\text{Métrica}_{\text{alternativo}} < \text{FD}_{\text{Successor}} \times \text{variance}$.
- **Na *RIB* (`show ip route 10.44.1.0`):** Observe os *Routing Descriptor Blocks* (*next-hops*) e confira se o `traffic share count` passa a ser maior que `1` no caminho de menor custo (distribuído de forma inversamente proporcional à métrica de cada caminho).

**Teste prático de encaminhamento e contadores:**

Dispare tráfego de `R01` para as *Loopbacks* de `R04` (`10.44.1.1`, `10.44.2.1` e `10.44.3.1`) e compare os contadores de saída em `GigabitEthernet1` e `GigabitEthernet2` (lembrando que, no estado atual em ECMP, a divisão tende a ser equilibrada e que um único fluxo `ping` com mesmo par `(src, dst)` pode cair em apenas um *bucket* do hash CEF):

```iosxe
R01# ping 10.44.1.1 repeat 20
R01# ping 10.44.2.1 repeat 20
R01# ping 10.44.3.1 repeat 20
R01# show interfaces GigabitEthernet1 | include packets output
R01# show interfaces GigabitEthernet2 | include packets output
R01# show interfaces GigabitEthernet1 | section Queueing
R01# show interfaces GigabitEthernet2 | section Queueing
R01# show ip cef exact-route 10.12.0.1 10.44.1.1
```

**Testes Realizados**  

```iosxe
R01#ping 10.44.1.1 repeat 20
Type escape sequence to abort.
Sending 20, 100-byte ICMP Echos to 10.44.1.1, timeout is 2 seconds:
!!!!!!!!!!!!!!!!!!!!
Success rate is 100 percent (20/20), round-trip min/avg/max = 1/3/4 ms
R01#
R01#
R01#ping 10.44.2.1 repeat 20
Type escape sequence to abort.
Sending 20, 100-byte ICMP Echos to 10.44.2.1, timeout is 2 seconds:
!!!!!!!!!!!!!!!!!!!!
Success rate is 100 percent (20/20), round-trip min/avg/max = 1/2/4 ms
R01#
R01#
R01#ping 10.44.3.1 repeat 20
Type escape sequence to abort.
Sending 20, 100-byte ICMP Echos to 10.44.3.1, timeout is 2 seconds:
!!!!!!!!!!!!!!!!!!!!
Success rate is 100 percent (20/20), round-trip min/avg/max = 1/2/4 ms
R01#
R01#
R01#show interfaces GigabitEthernet1 | include packets output
     657 packets output, 53629 bytes, 0 underruns
R01#
R01#show interfaces GigabitEthernet2 | include packets output
     542 packets output, 40395 bytes, 0 underruns
R01#
R01#show interfaces GigabitEthernet1 | section Queueing
  Queueing strategy: fifo
R01#
R01#show interfaces GigabitEthernet2 | section Queueing
  Queueing strategy: fifo
R01#
R01#show ip cef exact-route 10.12.0.1 10.44.1.1
10.12.0.1 -> 10.44.1.1 =>IP adj out of GigabitEthernet1, addr 10.12.0.2
R01#
```

![UCMP_RIB_VALIDATION](./Imagens/02.png).

## 3. Filtragem de Prefixos (`distribute-list` e Prefix-List) nas Redes `10.44.1.0/24`–`10.44.3.0/24`

### Controle de Entrada (`in`) e Saída (`out`) em `topology base`

No EIGRP Named Mode, a filtragem de rotas é executada dentro de `topology base` utilizando `distribute-list` com **IP Prefix-List**, permitindo bloquear prefixos na recepção (`in`) ou no anúncio (`out`) sem derrubar a vizinhança EIGRP.

Aplique o cenário abaixo na interface `GigabitEthernet0/2` de `R01` (que recebe anúncios de `R03 GigabitEthernet0/1`) para controlar seletivamente as redes `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`:

```iosx
! --- Prefix-List bloqueando 10.44.3.0/24 e permitindo 10.44.1.0/24 e 10.44.2.0/24 ---
R01(config)# ip prefix-list PL_FILTRO_10_44 seq 10 deny 10.44.3.0/24
R01(config)# ip prefix-list PL_FILTRO_10_44 seq 20 permit 10.44.1.0/24
R01(config)# ip prefix-list PL_FILTRO_10_44 seq 30 permit 10.44.2.0/24
R01(config)# ip prefix-list PL_FILTRO_10_44 seq 40 deny 0.0.0.0/0 le 32

! --- Aplicação na entrada (in) em R01 na interface GigabitEthernet0/2 (vizinho R03) ---
R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# topology base
R01(config-router-af-topology)# distribute-list prefix PL_FILTRO_10_44 in GigabitEthernet0/2
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

Logo que terminaos de aplicar as configurações recebemos o seguinte log no console indicando que as configurações foram alteradas e oEIGPfez o processo de de ressync:

**`*Dec 20 01:41:34.537: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.13.0.2 (GigabitEthernet2) is resync: intf route configuration changed`**

Verifique o comportamento antes e depois do filtro em `R01`:

```iosx
! --- Confirmação de que 10.44.3.0/24 não entra pela Gi0/2 e 10.44.1.0/24–10.44.2.0/24 permanecem ---
R01# show ip route 10.44.1.0
R01# show ip route 10.44.2.0
R01# show ip route 10.44.3.0
R01# show eigrp address-family ipv4 topology | include 10\.44\.
```

Agora vaos verificar:

```iosxe
R01#show ip route 10.44.1.0
Routing entry for 10.44.1.0/24
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.12.0.2 on GigabitEthernet1, 00:02:25 ago
  Routing Descriptor Blocks:
  * 10.12.0.2, from 10.12.0.2, 00:02:25 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
R01#
R01#
R01#
R01#show ip route 10.44.2.0
Routing entry for 10.44.2.0/24
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.12.0.2 on GigabitEthernet1, 00:02:40 ago
  Routing Descriptor Blocks:
  * 10.12.0.2, from 10.12.0.2, 00:02:40 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
R01#
R01#
R01#show ip route 10.44.3.0
Routing entry for 10.44.3.0/24
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.12.0.2 on GigabitEthernet1, 00:02:53 ago
  Routing Descriptor Blocks:
  * 10.12.0.2, from 10.12.0.2, 00:02:53 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
R01#
R01#
R01# show eigrp address-family ipv4 topology | include 10\.44\.
P 10.44.3.0/24, 1 successors, FD is 2048000
P 10.44.2.0/24, 1 successors, FD is 2048000
P 10.44.1.0/24, 1 successors, FD is 2048000
R01#
```

O que essas saídas provam (e o que não provam)

- **Alcançabilidade via `Gi1` preservada:** Os três `show ip route` mostram apenas `10.12.0.2` via `GigabitEthernet1`, sem *next-hop* `10.13.0.2` (`GigabitEthernet2`).
- **Topology Table:** O `| include 10\.44\.` só confirma que os 3 prefixos existem na tabela como `Passive`, com `1 successors` e `FD is 2048000` — ele não mostra de qual vizinho cada prefixo está vindo.
- **Detalhe importante:** Essas saídas sozinhas não provam que `10.44.3.0/24` foi bloqueada na `Gi2` (porque, mesmo antes do filtro, a `Gi2` já estava bem pior em métrica e não entrava na RIB). Para comprovar o efeito do filtro na `Gi2` de verdade, confirme se não há descritor `10.13.0.2` / `GigabitEthernet2` para `10.44.3.0/24` (ou teste o `out` no `R03`).

Execute os comandos abaixo em `R01` para validar o comportamento na *Topology Table*:

```iosxe
R01# show ip eigrp topology 10.44.3.0 255.255.255.0
R01# show ip eigrp topology all-links sorted
```

Vamos executar os comandos:

```iosxe
R01#show ip eigrp topology 10.44.3.0 255.255.255.0
EIGRP-IPv4 VR(ENCOR_LAB) Topology Entry for AS(100)/ID(1.1.1.1) for 10.44.3.0/24
  State is Passive, Query origin flag is 1, 1 Successor(s), FD is 2048000, RIB is 16000
  Descriptor Blocks:
  10.12.0.2 (GigabitEthernet1), from 10.12.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4
R01#

R01#show ip eigrp topology all-links sorted
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(1.1.1.1)
'Not printing routes in active state.'

Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.34.0.0/30, 1 successors, FD is 2621440
      Number of secondary paths: 0,
        via 10.12.0.2 (2621440/1966080), GigabitEthernet1
P 10.44.3.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
P 10.13.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet2
P 10.44.2.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
P 10.24.0.0/30, 1 successors, FD is 1966080
      Number of secondary paths: 0,
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
P 10.12.0.0/30, 1 successors, FD is 1310720
      Number of secondary paths: 0,
        via Connected, GigabitEthernet1
P 10.44.1.0/24, 1 successors, FD is 2048000
      Number of secondary paths: 0,
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1

R01#
```

---CONTINUAR DAQUI---

### Comportamento em Domínio Plano EIGRP vs. Hierarquia OSPF

Durante a bancada, observe que o EIGRP opera em um **domínio plano por Autonomous System (`AS 100`)**, sem divisões nativas em *Area 0* ou áreas periféricas como no OSPF. Por esse motivo, a contenção de escopo, a restrição de prefixos (`distribute-list`), a sumarização (`summary-address`) e o isolamento de borda (`eigrp stub`) são aplicados explicitamente nos pontos de controle da topologia.

## 4. Inspeção de Pacotes com Wireshark

Como todas as configurações (`delay`, `offset-list`, `variance` e `distribute-list`) já foram aplicadas, realize capturas no Wireshark diretamente nos enlaces do EVE-NG para **comprovar os comportamentos** no plano de controle:

- **Onde capturar:**
  - **Captura 1 — Enlace `R01 Gi1` ↔ `R02 Gi1`:** Para confirmar os *Hellos* e os pacotes *Update* ativos no caminho principal (*Successor*).
  - **Captura 2 — Enlace `R01 Gi2` ↔ `R03 Gi1`:** Para inspecionar o efeito da `offset-list` e da `distribute-list` aplicada em `R01` na interface `GigabitEthernet2`.
- **Como forçar o tráfego de atualização para captura (opcional):**
  - Caso queira observar pacotes `Update` imediatamente sem aguardar eventos naturais, execute um *soft resync* com `clear ip eigrp neighbors` ou remova e reaplique rapidamente a `distribute-list` em `R01 GigabitEthernet2`.
- **Filtros de exibição recomendados no Wireshark:**
  - `eigrp` — Exibe todos os pacotes do protocolo EIGRP (*Hello*, *Update*, *Query*, *Reply*, *ACK*).
  - `eigrp.opcode == 1` — Isola mensagens EIGRP *Update* trocadas durante o *resync* ou na propagação das rotas.
  - `ip.addr == 10.44.3.0 || eigrp` — Permite conferir a presença dos anúncios das redes `10.44.1.0/24` a `10.44.3.0/24` e validar a supressão de `10.44.3.0/24` na entrada de `R01 Gi2`.

**`R01 Gi1` ↔ `R02 Gi1`**  
  
![WIRESHARK](./Imagens/03.png)

![WIRESHARK](./Imagens/04.png)

![WIRESHARK](./Imagens/05.png)
  
***`R01 Gi2` ↔ `R03 Gi1`**

![WIRESHARK](./Imagens/06.png)

![WIRESHARK](./Imagens/07.png)

![WIRESHARK](./Imagens/08.png)

## 5. Checklist de Validação e Critérios de Aceitação

- [ ] Cabeamento e endereçamento IP configurados conforme a tabela de mapeamento (`Gi0/1` e `Gi0/2` em `R01`–`R04` e `Loopback1`–`Loopback3` em `R04`).
- [ ] Adjacências EIGRP (`ENCOR_LAB`, `AS 100`) estabelecidas e estáveis entre `R01`, `R02`, `R03` e `R04`.
- [ ] Ajuste de `delay` (e `offset-list` em `topology base`) aplicado em `R01 GigabitEthernet0/2` sem necessidade de alterar `bandwidth` nas interfaces físicas.
- [ ] Cálculo manual conferido: $\text{Métrica}_{\text{RIB}} = \text{Wide Metric} / 128$ (`show eigrp address-family ipv4 topology` vs. `show ip route`).
- [ ] UCMP validado com `variance`: apenas caminhos que atendem a $\text{RD} < \text{FD}$ e $\text{Métrica} < \text{FD} \times \text{variance}$ entram na *RIB* com `traffic share count` proporcionalmente inverso à métrica.
- [ ] Regra de filtragem aplicada com `distribute-list` e *Prefix-List* em `topology base` na interface `GigabitEthernet0/2` controlando os prefixos `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24` sem derrubar a vizinhança.
- [ ] Capturas salvas no Wireshark evidenciando os pacotes *EIGRP Update* antes e depois das alterações de métrica e filtragem.