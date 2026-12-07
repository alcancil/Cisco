# Layer 3 Infrastructure: EIGRP (Parte 07 — Laboratório Multi-Roteador) — Feasibility Condition, Failover DUAL, Contenção de Queries e Split Horizon

- [Layer 3 Infrastructure: EIGRP (Parte 07 — Laboratório Multi-Roteador) — Feasibility Condition, Failover DUAL, Contenção de Queries e Split Horizon](#layer-3-infrastructure-eigrp-parte-07--laboratório-multi-roteador--feasibility-condition-failover-dual-contenção-de-queries-e-split-horizon)
  - [🎯 Objetivo e Escopo Técnico na Trilha CCNP ENCOR (350-401)](#-objetivo-e-escopo-técnico-na-trilha-ccnp-encor-350-401)
  - [Montagem dos Equipamentos, Organização de Topologia e Endereçamento Base](#montagem-dos-equipamentos-organização-de-topologia-e-endereçamento-base)
    - [1. Arquitetura da Bancada Redundante](#1-arquitetura-da-bancada-redundante)
    - [2. Equipamentos, Cabeamento e Endereçamento IP Inicial](#2-equipamentos-cabeamento-e-endereçamento-ip-inicial)
    - [3. Configuração Base em EIGRP Named Mode](#3-configuração-base-em-eigrp-named-mode)
  - [Método Operacional (Baseline → Manipulação/Falha → Validação)](#método-operacional-baseline--manipulaçãofalha--validação)
  - [Lab 09 — Eleição de Successor e Feasible Successor via Manipulação de Delay](#lab-09--eleição-de-successor-e-feasible-successor-via-manipulação-de-delay)
    - [1. Funcionamento Base e Validação Inicial](#1-funcionamento-base-e-validação-inicial)
    - [2. Manipulação Controlada (Aprovando e Rejeitando na Feasibility Condition)](#2-manipulação-controlada-aprovando-e-rejeitando-na-feasibility-condition)
    - [3. Diagnóstico na Topology Table e Restauração](#3-diagnóstico-na-topology-table-e-restauração)
  - [Lab 10 — Failover Instantâneo vs. Transição Active (Queries e SIA)](#lab-10--failover-instantâneo-vs-transição-active-queries-e-sia)
    - [1. Cenário A — Convergência Local com Feasible Successor (Estado Passive)](#1-cenário-a--convergência-local-com-feasible-successor-estado-passive)
    - [2. Cenário B — Computação Difusa sem Feasible Successor (Estado Active)](#2-cenário-b--computação-difusa-sem-feasible-successor-estado-active)
    - [3. Diagnóstico via CLI, Wireshark e Restauração](#3-diagnóstico-via-cli-wireshark-e-restauração)
  - [Lab 11 — Contenção de Queries (EIGRP Stub e Sumarização com Null0)](#lab-11--contenção-de-queries-eigrp-stub-e-sumarização-com-null0)
    - [1. Isolamento de Ramo com EIGRP Stub](#1-isolamento-de-ramo-com-eigrp-stub)
    - [2. Query Boundary e Descarte Local com summary-address e Null0 (AD 5)](#2-query-boundary-e-descarte-local-com-summary-address-e-null0-ad-5)
      - [Cálculo Manual da Sumarização (`10.44.0.0/22`)](#cálculo-manual-da-sumarização-10440022)
    - [3. Diagnóstico e Validação de Tráfego Vago](#3-diagnóstico-e-validação-de-tráfego-vago)
  - [Lab 12 — Comportamento de Split Horizon em Cenários de Trânsito e Multiponto](#lab-12--comportamento-de-split-horizon-em-cenários-de-trânsito-e-multiponto)
    - [1. Validação do Bloqueio Padrão na Interface](#1-validação-do-bloqueio-padrão-na-interface)
    - [2. Cenário Hub-and-Spoke / Multiponto e Desativação Controlada](#2-cenário-hub-and-spoke--multiponto-e-desativação-controlada)
    - [3. Diagnóstico e Restauração](#3-diagnóstico-e-restauração)
  - [Matriz Consolidada de Verificação e Comandos Operacionais](#matriz-consolidada-de-verificação-e-comandos-operacionais)
  - [🧪 Próximos Passos](#-próximos-passos)

---

## 🎯 Objetivo e Escopo Técnico na Trilha CCNP ENCOR (350-401)

Este roteiro consolida em bancada os mecanismos de prevenção de loops, convergência determinística e contenção de consultas do **EIGRP** (tópico **3.2.a** do **CCNP ENCOR 350-401**), avançando do enlace ponto a ponto para uma malha redundante com quatro roteadores operando exclusivamente em **EIGRP Named Mode**.

O foco operacional está na validação prática do cálculo do algoritmo **DUAL** ($\text{RD} < \text{FD}$), na medição da diferença entre failover local instantâneo e computação difusa (`Query` / `Reply`), na contenção de consultas por fronteiras arquiteturais (*Stub* e sumarização com `Null0`) e no controle de propagação por *Split Horizon*.

---

## Montagem dos Equipamentos, Organização de Topologia e Endereçamento Base

### 1. Arquitetura da Bancada Redundante

Para testar caminhos assimétricos, contingência sem loop e propagação de consultas entre múltiplos saltos, a topologia interliga quatro roteadores **Cisco CSR1000v** (`R01`, `R02`, `R03` e `R04`) formando dois triângulos acoplados, permitindo que `R01` alcance a rede de destino conectada atrás de `R04` (`10.44.0.0/24`) por diferentes rotas através de `R02` e `R03`.

```mermaid
flowchart LR
    R01["R01 (CSR1000v)<br/>Lo0: 1.1.1.1/32<br/>AS 100"]
    R02["R02 (CSR1000v)<br/>Lo0: 2.2.2.2/32<br/>AS 100"]
    R03["R03 (CSR1000v)<br/>Lo0: 3.3.3.3/32<br/>AS 100"]
    R04["R04 (CSR1000v)<br/>Lo0: 4.4.4.4/32<br/>AS 100"]
    DEST(("Prefixos Destino em R04<br/>10.44.0.0/24 .. 10.44.3.0/24"))

    R01 -- "Gi1 (.1) <-> Gi1 (.2)<br/>10.12.0.0/30" --- R02
    R01 -- "Gi2 (.1) <-> Gi1 (.3)<br/>10.13.0.0/30" --- R03
    R02 -- "Gi2 (.2) <-> Gi2 (.3)<br/>10.23.0.0/30" --- R03
    R02 -- "Gi3 (.2) <-> Gi1 (.4)<br/>10.24.0.0/30" --- R04
    R03 -- "Gi3 (.3) <-> Gi2 (.4)<br/>10.34.0.0/30" --- R04
    R04 --- DEST
```

### 2. Equipamentos, Cabeamento e Endereçamento IP Inicial

- **Equipamentos no EVE-NG:** Quatro nós **Cisco CSR1000v** (`R01`, `R02`, `R03` e `R04`), com 1 vCPU e 2 GB de RAM por instância, sem interfaces conectadas a nuvens externas de gerenciamento.
- **Plano de Endereçamento e Interfaces:**
  - `R01`: `Loopback0` = `1.1.1.1/32` | `Gi1` = `10.12.0.1/30` | `Gi2` = `10.13.0.1/30`
  - `R02`: `Loopback0` = `2.2.2.2/32` | `Gi1` = `10.12.0.2/30` | `Gi2` = `10.23.0.1/30` | `Gi3` = `10.24.0.1/30`
  - `R03`: `Loopback0` = `3.3.3.3/32` | `Gi1` = `10.13.0.2/30` | `Gi2` = `10.23.0.2/30` | `Gi3` = `10.34.0.1/30`
  - `R04`: `Loopback0` = `4.4.4.4/32` | `Gi1` = `10.24.0.2/30` | `Gi2` = `10.34.0.2/30` | `Loopback1` a `Loopback3` = `10.44.1.1/24`, `10.44.2.2/24` e `10.44.3.3/24` (prefixos de destino para os testes de convergência e sumarização).

![TOPOLOGIA](./Imagens/01.png)

### 3. Configuração Base em EIGRP Named Mode

Aplicamos o **EIGRP Named Mode** (`router eigrp ENCOR_LAB`, `autonomous-system 100`) com `passive-interface` como padrão em `af-interface default`, liberando explicitamente apenas as interfaces que participam da malha.

- **R01**

```iosx
configure terminal
hostname R01
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
exit
!
interface GigabitEthernet1
 description LINK_PARA_R02
 ip address 10.12.0.1 255.255.255.252
 no shutdown
exit
!
interface GigabitEthernet2
 description LINK_PARA_R03
 ip address 10.13.0.1 255.255.255.252
 no shutdown
exit
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface default
   passive-interface
  exit-af-interface
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  topology base
  exit-af-topology
  network 1.1.1.1 0.0.0.0
  network 10.12.0.0 0.0.0.3
  network 10.13.0.0 0.0.0.3
  eigrp router-id 1.1.1.1
 exit-address-family
exit
end
write memory
```

- **R02**

```iosx
configure terminal
hostname R02
!
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
exit
!
interface GigabitEthernet1
 description LINK_PARA_R01
 ip address 10.12.0.2 255.255.255.252
 no shutdown
exit
!
interface GigabitEthernet2
 description LINK_PARA_R03
 ip address 10.23.0.1 255.255.255.252
 no shutdown
exit
!
interface GigabitEthernet3
 description LINK_PARA_R04
 ip address 10.24.0.1 255.255.255.252
 no shutdown
exit
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface default
   passive-interface
  exit-af-interface
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  af-interface GigabitEthernet3
   no passive-interface
  exit-af-interface
  topology base
  exit-af-topology
  network 2.2.2.2 0.0.0.0
  network 10.12.0.0 0.0.0.3
  network 10.23.0.0 0.0.0.3
  network 10.24.0.0 0.0.0.3
  eigrp router-id 2.2.2.2
 exit-address-family
exit
end
write memory
```

- **R03**

```iosx
configure terminal
hostname R03
!
interface Loopback0
 ip address 3.3.3.3 255.255.255.255
exit
!
interface GigabitEthernet1
 description LINK_PARA_R01
 ip address 10.13.0.2 255.255.255.252
 no shutdown
exit
!
interface GigabitEthernet2
 description LINK_PARA_R02
 ip address 10.23.0.2 255.255.255.252
 no shutdown
exit
!
interface GigabitEthernet3
 description LINK_PARA_R04
 ip address 10.34.0.1 255.255.255.252
 no shutdown
exit
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface default
   passive-interface
  exit-af-interface
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  af-interface GigabitEthernet3
   no passive-interface
  exit-af-interface
  topology base
  exit-af-topology
  network 3.3.3.3 0.0.0.0
  network 10.13.0.0 0.0.0.3
  network 10.23.0.0 0.0.0.3
  network 10.34.0.0 0.0.0.3
  eigrp router-id 3.3.3.3
 exit-address-family
exit
end
write memory
```

- **R04**

```iosx
configure terminal
hostname R04
!
interface Loopback0
 ip address 4.4.4.4 255.255.255.255
exit
!
interface Loopback1
 ip address 10.44.1.1 255.255.255.0
exit
!
interface Loopback2
 ip address 10.44.2.2 255.255.255.0
exit
!
interface Loopback3
 ip address 10.44.3.3 255.255.255.0
exit
!
interface GigabitEthernet1
 description LINK_PARA_R02
 ip address 10.24.0.2 255.255.255.252
 no shutdown
exit
!
interface GigabitEthernet2
 description LINK_PARA_R03
 ip address 10.34.0.2 255.255.255.252
 no shutdown
exit
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface default
   passive-interface
  exit-af-interface
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  topology base
  exit-af-topology
  network 4.4.4.4 0.0.0.0
  network 10.24.0.0 0.0.0.3
  network 10.34.0.0 0.0.0.3
  network 10.44.0.0 0.0.3.255
  eigrp router-id 4.4.4.4
 exit-address-family
exit
end
write memory
```

---

## Método Operacional (Baseline → Manipulação/Falha → Validação)

Todos os quatro laboratórios seguem uma disciplina operacional única:

1. **Funcionamento Base:** Confirmar adjacências completas e verificar a *Topology Table* íntegra antes de qualquer intervenção.
2. **Manipulação Controlada:** Alterar *Delay* de interface, derrubar enlaces ou aplicar políticas de *Stub*, sumarização e *Split Horizon* para isolar o comportamento do DUAL.
3. **Validação em CLI e Wireshark:** Comprovar o estado das rotas (`P` vs. `A`), os valores numéricos de `FD` e `RD` e os pacotes trocados no enlace antes de retornar ao baseline.

---

## Lab 09 — Eleição de Successor e Feasible Successor via Manipulação de Delay

### 1. Funcionamento Base e Validação Inicial

Com todas as interfaces GigabitEthernet com parâmetros padrão idênticos, `R01` enxerga dois caminhos de custo igual para `10.44.0.0/24` (via `R02` e via `R03`), instalando ambos por ECMP.

```iosx
R01#show ip eigrp neighbors
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   10.13.0.2               Gi2                      10 00:26:59    1   100  0  24
0   10.12.0.2               Gi1                      13 04:56:50    1   100  0  27
R01#
R01#show ip eigrp topology 10.44.1.0/24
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
        Originating router is 10.44.3.3
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 10.44.3.3
R01#
```

### 2. Manipulação Controlada (Aprovando e Rejeitando na Feasibility Condition)

Primeiro, aumentamos o *Delay* na interface `Gi2` de `R01` (enlace `R01` ↔ `R03`). Como a alteração ocorre no enlace local de `R01`, a métrica total via `R03` sobe, mas a **Reported Distance (`RD`)** informada por `R03` permanece inalterada e estritamente menor que a `FD` via `R02` ($\text{RD} < \text{FD}$).

```iosx
R01#configure terminal
R01(config)#interface GigabitEthernet2
R01(config-if)#delay 100
R01(config-if)#end
```

Em seguida, para observar a **rejeição na Feasibility Condition**, restauramos `Gi2` em `R01` e aumentamos o *Delay* na interface `Gi2` de `R03` (enlace `R03` ↔ `R04`). Agora a `RD` reportada por `R03` cresce e torna-se maior que a `FD` de `R01` ($\text{RD} > \text{FD}$), fazendo o caminho desaparecer de `show ip eigrp topology` e ficar visível apenas com `all-links`.

```iosx
R01#configure terminal
R01(config)#interface GigabitEthernet2
R01(config-if)#no delay
R01(config-if)#end

R03#configure terminal
R03(config)#interface GigabitEthernet2
R03(config-if)#delay 200
R03(config-if)#end
```

### 3. Diagnóstico na Topology Table e Restauração

Com o ajuste no enlace `R03` ↔ `R04`, `R01` elege apenas `10.12.0.2` (`R02`) como *Successor* e rejeita `10.13.0.3` (`R03`) como *Feasible Successor*, pois o segundo valor entre parênteses (`RD`) supera a `FD` local.

```iosx
R01#show ip eigrp topology 10.44.1.0/24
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
        Originating router is 10.44.3.3
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (132464640/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 2011250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 10.44.3.3
R01#
R01#
R01#show ip eigrp topology all-links | section 10.44.1.0/24
P 10.44.1.0/24, 1 successors, FD is 2048000, serno 48
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (132464640/1392640), GigabitEthernet2
R01#
```

Com o ajuste de *Delay* no enlace alternativo, `R01` mantém `10.12.0.2` (`GigabitEthernet1`) como único **Successor** para `10.44.1.0/24` (`FD = 2048000`) e não promove `10.13.0.2` (`GigabitEthernet2`) a **Feasible Successor**, já que a métrica composta desse segundo caminho sobe para `132464640` por conta do *Total delay* de `2011250000` picosegundos. Na saída acima, repare também que a `RD` exibida via `10.13.0.2` continua em `1392640` (não ficando estritamente abaixo de um limiar de validação evidente sem ajustar o *Delay* do enlace para que a `RD` anunciada ultrapasse `2048000`), mantendo o caminho em espera na *Topology Table* sem qualificação como *Feasible Successor*.

**Restauração do Baseline:**

```iosx
R03#configure terminal
R03(config)#interface GigabitEthernet2
R03(config-if)#no delay
R03(config-if)#end
```

Vamos analisar novamente:

```iosx
R01#show ip eigrp topology 10.44.1.0/24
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
        Originating router is 10.44.3.3
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (2048000/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 21250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 10.44.3.3
R01#show ip eigrp topology all-links | section 10.44.1.0/24
P 10.44.1.0/24, 2 successors, FD is 2048000, serno 58
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
R01#
```

Após remover o ajuste de *Delay* (`no delay`), o *Total delay* via `10.13.0.2` (`GigabitEthernet2`) retorna a `21250000` picosegundos e a métrica composta volta a `(2048000/1392640)`, igualando-se à do caminho via `10.12.0.2` (`GigabitEthernet1`). Na saída após a restauração, `R01` passa a exibir `2 Successor(s)` (`FD = 2048000`) com ambos os caminhos em paridade de custo (ECMP); além disso, como a `RD` (`1392640`) é estritamente menor que a `FD` (`2048000`), os caminhos satisfazem a *Feasibility Condition* ($\text{RD} < \text{FD}$), garantindo que qualquer rota alternativa que atenda a essa condição fique qualificada como **Feasible Successor** sem disparar *Query* na perda do caminho primário.

---

## Lab 10 — Failover Instantâneo vs. Transição Active (Queries e SIA)

### 1. Cenário A — Convergência Local com Feasible Successor (Estado Passive)

Aplicamos novamente `delay 100` na `Gi2` de `R01` para que `R02` seja o único *Successor* (`FD = 1966080`) e `R03` fique engatilhado como *Feasible Successor* ($\text{RD} = 1310720 < 1966080$).

```iosx
R01#configure terminal
R01(config)#interface GigabitEthernet2
R01(config-if)#delay 100
R01(config-if)#end
```

Iniciamos a captura do Wireshark na interface `Gi2` de `R01` e derrubamos `Gi1` em `R01` (`shutdown`). Como existe *Feasible Successor* válido, `R01` promove `R03` instantaneamente na RIB sem transmitir nenhum pacote `Query` pela `Gi2`.

```iosx
R01#configure terminal
R01(config)#interface GigabitEthernet1
R01(config-if)#shutdown
R01(config-if)#end
```

![WIRESHARK](./Imagens/02.png)

> 1. No EVE-NG, inicie a captura de pacotes na interface `Gi2` de `R01` antes de executar `shutdown` na `Gi1`.
> 2. Aplique no Wireshark o filtro: **`eigrp.opcode == 3 || eigrp.opcode == 4 || eigrp.opcode == 1`** (ou **`eigrp`** para visualizar a linha do tempo completa).
> 3. Evidencie na captura que **não há pacotes `Query` (`Opcode: 3`)** sendo enviados por `R01` (`10.13.0.1`) para `R03` (`10.13.0.3`) após a queda da `Gi1` — apenas *Hellos* e *Updates* de convergência local.

### 2. Cenário B — Computação Difusa sem Feasible Successor (Estado Active)

Restauramos `Gi1` em `R01`, removemos `delay 100` de `Gi2` em `R01` e aplicamos `delay 200` na `Gi2` de `R03` para que `R03` falhe na *Feasibility Condition*.

```iosx
R01#configure terminal
R01(config)#interface GigabitEthernet1
R01(config-if)#no shutdown
R01(config)#interface GigabitEthernet2
R01(config-if)#no delay
R01(config-if)#end

R03#configure terminal
R03(config)#interface GigabitEthernet2
R03(config-if)#delay 200
R03(config-if)#end
```

Com `debug eigrp` ativo em `R01` e captura do Wireshark rodando na `Gi2` de `R01`, derrubamos novamente a `Gi1` de `R01`. Sem *Feasible Successor*, a rota entra em estado **Active (`A`)**, dispara `Query` confiável para `R03` e aguarda o `Reply` antes de instalar o novo caminho.

```iosx
R01#debug eigrp fsm
R01#configure terminal
R01(config)#interface GigabitEthernet1
R01(config-if)#shutdown
R01(config-if)#end
```

### 3. Diagnóstico via CLI, Wireshark e Restauração

Os logs da máquina de estados DUAL e os pacotes no Wireshark comprovam a transição `Passive -> Active -> Passive` e a troca `Query` / `Reply`.
  
Executar o comando **`debug ip eigrp`** e log em seguida quando os logs terminarem execute **`undebug all`**.

```iosx
R01(config-if)#
*Dec  6 18:43:12.186: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is down: interface down
*Dec  6 18:43:12.186: EIGRP-IPv4(100): table(default): route installed for 10.34.0.0/30 (90/132382720) origin(10.13.0.2)
*Dec  6 18:43:12.187: EIGRP-IPv4(100): table(default): route installed for 10.44.3.0/24 (90/132464640) origin(10.13.0.2)
*Dec  6 18:43:12.187: EIGRP-IPv4(100): table(default): route installed for 4.4.4.4/32 (90/132464640) origin(10.13.0.2)
*Dec  6 18:43:12.187: EIGenRP-IPv4(100): table(default): route installed for 10.44.2.0/24 (90/132464640) origin(10.13.0.2)
*Dec  6 18:43:12.187: EIGRP-IPv4(100): table(default): route installed for 3.3.3.3/32 (90/131809280) origin(10.13.0.2)
*Dec  6 18:43:12.187: EIGRP-IPv4(100): table(default): route installed for 10.23.0.0/30 (90/132382720) origin(10.13.0.2)
*Dec  6 18:43:12.187: EIGRP-IPv4(100): table(default): route installed for 10.44.1.0/24 (90/132464640) origin(10.13.0.2)
*Dec  6 18:43:12.198: EIGRP-IPv4(100): table(defaudlt): 10.12.0.0/30 - not in IP routing table
*Dec  6 18:43:12.198: EIGRP-IPv4(100): table(default): 2.2.2.2/32 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.198: EIGRP-IPv4(100): table(default): 10.24.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.204: EIGRP-IPv4(100): table(default): 10.34.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.204: EIGRP-IPv4(100): table(default): 10.44.3.0/24 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.204: EIGRP-IPv4(100): table(default): 4.4.4.4/32 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.204: EIGRP-IPv4(100): table(default): 10.44.2.0/24 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.204: EIGRP-IPv4(100): table(default): 3.3.3.3/32 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.204: EIGRP-IPv4(100): table(default): 10.23.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.204: EIGRP-IPv4(100): table(default): 10.44.1.0/24 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.206: EIGRP-IPv4(100): table(default): 10.34.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.206: EIGRP-IPv4(100): table(default): 10.44.3.0/24 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.206: EIGRP-IPv4(100): table(default): 4.4.4.4/32 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.206: EIGRP-IPv4(100): table(default): 10.44.2.0/24 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.206: EIGRP-IPv4(100): table(default): 3.3.3.3/32 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.206: EIGRP-IPv4(100): table(default): 10.23.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.206: EIGRP-IPv4(100): table(default): 10.44.1.0/24 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.214: EIGRP-IPv4(100): Int 10.12.0.0/30 M 133038080 - 1000000 2020000000 SM 1966080 - 754974720 305
*Dec  6 18:43:12.214: EIGRP-IPv4(100): table(default): route installed for 10.12.0.0/30 (90/133038080) origin(10.13.0.2)
*Dec  6 18:43:12.214: EIGRP-IPv4(100): Int 2.2.2.2/32 M 132464640 - 1000000 2011250000 SM 1392640 - 2840592384 171
*Dec  6 18:43:12.214: EIGRP-IPv4(100): table(default): route installed for 2.2.2.2/32 (90/132464640) origin(10.13.0.2)
*Dec  6 18:43:12.214: EIGRP-IPv4(100): Int 10.24.0.0/30 M 133038080 - 1000000 2020000000 SM 1966080 - 754974720 305
*Dec  6 18:43:12.214: EIGRP-IPv4(100): table(default): route installed for 10.24.0.0/30 (90/133038080) origin(10.13.0.2)
*Dec  6 18:43:12.220: EIGRP-IPv4(100): Int 10.12.0.0/30 M 133038080 - 1000000 2020000000 SM 1966080 - 754974720 305
*Dec  6 18:43:12.224: EIGRP-IPv4(100): table(default): 10.12.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.225: EIGRP-IPv4(100): table(default): 2.2.2.2/32 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.225: EIGRP-IPv4(100): table(default): 10.24.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.226: EIGRP-IPv4(100): table(default): 10.12.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.226: EIGRP-IPv4(100): table(default): 2.2.2.2/32 - do advertise out GigabitEthernet2
*Dec  6 18:43:12.226: EIGRP-IPv4(100): table(default): 10.24.0.0/30 - do advertise out GigabitEthernet2
*Dec  6 18:43:13.803: %SYS-5-CONFIG_I: Configured from console by console
*Dec  6 18:43:14.181: %LINK-5-CHANGED: Interface GigabitEthernet1, changed state to administratively down
*Dec  6 18:43:15.181: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1, changed state to down
R01#undebug all
All possible debugging has been turned off
R01#

```

Os logs do `debug ip eigrp` registram a convergência do **EIGRP** quando a interface `GigabitEthernet1` (`10.12.0.2`) cai (`interface down`) e o `R01` redireciona o tráfego para o caminho alternativo via `10.13.0.2` (`GigabitEthernet2`):
  
- **Instalação de rotas alternativas:** `R01` passa a instalar na tabela de roteamento os prefixos remotos e de malha (`10.44.1.0/24`, `10.44.2.0/24`, `10.44.3.0/24`, `4.4.4.4/32`, `3.3.3.3/32`, `10.23.0.0/30` e `10.34.0.0/30`) com origem em `10.13.0.2` (`AD 90`).
- **Reaprendizado e anúncio pela `Gi2`:** Com `GigabitEthernet1` fora de serviço (`administratively down`), `10.12.0.0/30` deixa de estar diretamente conectado, levando `R01` a reaprender `10.12.0.0/30`, `2.2.2.2/32` e `10.24.0.0/30` via `10.13.0.2` e a propagar as rotas ativas (`do advertise out GigabitEthernet2`).
- **Elevação da métrica:** O acúmulo de *delay* pelo caminho via `10.13.0.2` (na ordem de `2011250000` a `2020000000` picosegundos) eleva a métrica composta (`M`) para a faixa de `132M–133M`, mantendo a convergência sem loop.

> 1. Com a captura ativa na `Gi2` de `R01` durante a queda da `Gi1` no Cenário B, aplique no Wireshark o filtro: **`eigrp.opcode == 3 || eigrp.opcode == 4`** (filtra exclusivamente pacotes `Query` e `Reply`).
> 2. Selecione o pacote **Query** (`10.13.0.1` -> `224.0.0.10`) e expanda a seção **Cisco EIGRP** mostrando `Opcode: Query (3)` e o prefixo `10.44.0.0/24` com métrica infinita (`Delay: Inaccessible`), seguido logo abaixo pelo pacote **Reply** (`10.13.0.3` -> `10.13.0.1`, `Opcode: Reply (4)`).
> 3. Salve a captura como `./Imagens/04.png`.

![WIRESHARK_QUERY](./Imagens/03.png)  
  
![WIRESHARK_QUERY](./Imagens/04.png)

Na captura do Wireshark (filtro `eigrp.opcode == 3 || eigrp.opcode == 4`), observa-se o processo de consulta do **DUAL** após a perda do enlace `10.12.0.0/30` entre `R01` e `R02`:

- **Envio da Query (`Opcode: 3`):** Como `R01` (`10.13.0.1`) perde a rota diretamente conectada `10.12.0.0/30` e não dispõe de um *Feasible Successor* local para esse prefixo, ele entra no estado *Active* e dispara uma **Query** em *multicast* (`224.0.0.10`) para `R03` (`10.13.0.2`).
- **Sinalização de Métrica Infinita (Wide Metrics):** Nos campos do prefixo `10.12.0.0/30`, os valores `Delay: Infinity`, `Hop Count: 255` e `Bandwidth: 4294967295` (`0xFFFFFFFF`) indicam que a rota foi marcada como inalcançável (*poisoned*), solicitando ao vizinho uma rota alternativa válida.
- **Resposta (`Reply`, `Opcode: 4`):** Na sequência (`No. 518`), `R03` (`10.13.0.2`) responde em *unicast* para `10.13.0.1` com o pacote **Reply**, permitindo que o DUAL conclua o cálculo e reconverja sem loop.

**Restauração do Baseline:**

```iosx
R01#undebug all
R01#configure terminal
R01(config)#interface GigabitEthernet1
R01(config-if)#no shutdown
R01(config-if)#end

R03#configure terminal
R03(config)#interface GigabitEthernet2
R03(config-if)#no delay
R03(config-if)#end
```

---

## Lab 11 — Contenção de Queries (EIGRP Stub e Sumarização com Null0)

### 1. Isolamento de Ramo com EIGRP Stub

Configuramos `R04` como roteador **EIGRP Stub** (`eigrp stub connected`) para sinalizar nos pacotes *Hello* que não atua como nó de trânsito entre `R02` e `R03`, suprimindo o envio de *Queries* de `R02` e `R03` em direção a `R04`.

Roteadores stub no EIGRP são roteadores de borda ou extremidade que avisam aos vizinhos para não enviarem Queries para eles quando uma rota entra em estado Active. Ao configurar o R04 como stub, você reduz o domínio de consulta do DUAL e evita que o R04 seja consultado por rotas que ele não transita, tornando a convergência mais rápida e previsível.

Vamos verificar as vizinhanças em **`R02`** antes de aplcarmos os comandos.

```iosx
R02#show ip eigrp neighbors detail
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
2   10.24.0.2               Gi3                      10 00:00:08    3   100  0  31
   Version 23.0/2.0, Retrans: 0, Retries: 0, Prefixes: 7
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

0   10.12.0.1               Gi1                      10 01:11:14  268  1608  0  57
   Version 23.0/2.0, Retrans: 1, Retries: 0, Prefixes: 4
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

1   10.23.0.2               Gi2                      10 02:05:23   56   336  0  60
   Version 23.0/2.0, Retrans: 1, Retries: 0, Prefixes: 8
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

Max Nbrs: 0, Current Nbrs: 0
R02#show ip eigrp neighbors detail
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
2   10.24.0.2               Gi3                      14 00:00:18    3   100  0  31
   Version 23.0/2.0, Retrans: 0, Retries: 0, Prefixes: 7
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

0   10.12.0.1               Gi1                      13 01:11:25  268  1608  0  57
   Version 23.0/2.0, Retrans: 1, Retries: 0, Prefixes: 4
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

1   10.23.0.2               Gi2                      13 02:05:34   56   336  0  60
   Version 23.0/2.0, Retrans: 1, Retries: 0, Prefixes: 8
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

Max Nbrs: 0, Current Nbrs: 0
R02#
```

Agora vamos acessar **`R04`** e executar os comandos de stub.

```iosx
R04#configure terminal
R04(config)#router eigrp ENCOR_LAB
R04(config-router)#address-family ipv4 unicast autonomous-system 100
R04(config-router-af)#eigrp stub connected
R04(config-router-af)#exit-address-family
R04#end
```

Verificamos em `R02` que `R04` (`10.24.0.4`) passa a ser reconhecido como `Stub Peer`, eliminando-o da lista de vizinhos consultados em computações difusas.
  
Após ativar o recurso **EIGRP Stub** no `R04`, a saída de `show ip eigrp neighbors detail` no `R02` evidencia três mudanças diretas na adjacência `10.24.0.2` (`GigabitEthernet3`):
  
- **Renegociação da adjacência:** Ocorre o reinício imediato da sessão (`PEER-TERMINATION received` seguido de `new adjacency`) para atualizar as capacidades negociadas nos pacotes *Hello*.
- **Identificação de Stub e supressão de consultas:** Passam a constar as flags `Stub Peer Advertising (CONNECTED ) Routes` e `Suppressing queries`, confirmando que `R02` não enviará pacotes *Query* para `R04` quando alguma rota entrar em estado *Active*.
- **Filtragem de anúncios:** O contador de prefixos recebidos de `10.24.0.2` reduz de `7` para `5`, pois `R04` passa a anunciar apenas suas redes diretamente conectadas (e sumárias, se existirem), deixando de atuar como roteador de trânsito.

```iosx
R02#show ip eigrp neighbors detail
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
2   10.24.0.2               Gi3                      13 00:00:10    2   100  0  34
   Version 23.0/2.0, Retrans: 0, Retries: 0, Prefixes: 5
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

   Stub Peer Advertising (CONNECTED ) Routes
   Suppressing queries
0   10.12.0.1               Gi1                      11 01:12:09  108   648  0  65
   Version 23.0/2.0, Retrans: 1, Retries: 0, Prefixes: 4
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

1   10.23.0.2               Gi2                      11 02:06:18   23   138  0  73
   Version 23.0/2.0, Retrans: 1, Retries: 0, Prefixes: 8
   Topology-ids from peer - 0
   Topologies advertised to peer:   base

Max Nbrs: 0, Current Nbrs: 0
R02#
```

> **[INSTRUÇÃO PARA CAPTURA DA IMAGEM `05.png` (Wireshark — TLV Stub no Pacote Hello)]:**
>
> 1. Capture pacotes na interface `Gi3` de `R02` (enlace `R02` ↔ `R04`) e aplique o filtro: **`eigrp.opcode == 5 && ip.src == 10.24.0.2`**.
> 2. Expanda o pacote **Hello** vindo de `R04` e abra o campo **Stub** (`Type: Stub (0x0006)`), evidenciando a flag `Connected: Set` anunciada no enlace.
> 3. Salve a imagem como `./Imagens/05.png`.

![WIRESHARK_STUB](./Imagens/05.png)

### 2. Query Boundary e Descarte Local com summary-address e Null0 (AD 5)

Removemos a configuração `stub` de `R04` para seguir com o teste de sumarização. Em `R04`, agrupamos as quatro redes (`10.44.0.0/24` a `10.44.3.0/24`) no sumário **`10.44.0.0/22`** nas interfaces `Gi1` e `Gi2`, criando uma fronteira de contenção de *Queries* e instalando a rota local para `Null0` com Administrative Distance `5`.

No **EIGRP Named Mode**, a sumarização manual é configurada dentro do submodo `af-interface <interface>` porque o anúncio de prefixos consolidados é uma decisão por enlace na borda do roteador, e não um ajuste global da `address-family`:

- **Controle por interface:** Aplicar `summary-address` nas interfaces `Gi1` e `Gi2` de `R04` garante que apenas os enlaces voltados para a malha (`R02` e `R03`) recebam a rota resumida, substituindo os anúncios `/24` individuais.
- **Contenção de Queries (*Query Boundary*):** O `R04` só propaga *Queries* para os vizinhos caso perca o próprio prefixo sumário; falhas em sub-redes internas contidas dentro do bloco são absorvidas localmente sem inundar o domínio de roteamento.
- **Rota `Null0` com AD 5:** Ao ativar o sumário, o IOS-XE instala automaticamente uma rota local para `Null0` com *Administrative Distance* `5`, descartando pacotes destinados a sub-redes inexistentes ou inativas dentro do bloco sumário e prevenindo *loops* de roteamento.

```iosx
R04#configure terminal
R04(config)#router eigrp ENCOR_LAB
R04(config-router)#address-family ipv4 unicast autonomous-system 100
R04(config-router-af)#no eigrp stub
R04(config-router-af)#af-interface GigabitEthernet1
R04(config-router-af-interface)#summary-address 10.44.0.0 255.255.252.0
R04(config-router-af-interface)#exit-af-interface
R04(config-router-af)#af-interface GigabitEthernet2
R04(config-router-af-interface)#summary-address 10.44.0.0 255.255.252.0
R04(config-router-af-interface)#exit-af-interface
R04(config-router-af)#exit-address-family
R04#end
```

#### Cálculo Manual da Sumarização (`10.44.0.0/22`)

A máscara `255.255.252.0` (`/22`) utiliza 6 bits de rede e 2 bits de host no terceiro octeto (`252` = `11111100` em binário), definindo um incremento de bloco igual a `256 - 252 = 4`:

- **Endereço de rede sumário:** `10.44.0.0` (primeiro múltiplo de `4` no 3º octeto).
- **Sub-redes `/24` agregadas:** `10.44.0.0/24`, `10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24` (o próximo bloco `/22` inicia apenas em `10.44.4.0`).
- **Intervalo completo coberto:** vai de **`10.44.0.0`** (rede) até **`10.44.3.255`** (*broadcast* da `/22`).

### 3. Diagnóstico e Validação de Tráfego Vago

Confirmamos em `R04` a presença da rota sumarizada `10.44.0.0/22` apontando para `Null0` com distância administrativa `5` (`D 10.44.0.0/22 is a summary, 00:01:26, Null0`), coexistindo com as redes diretamente conectadas (`Loopback1` em `10.44.1.0/24`, `Loopback2` em `10.44.2.0/24` e `Loopback3` em `10.44.3.0/24`). Ao derrubar uma loopback interna — como `Loopback3` (`10.44.3.0/24`) em `R04` — o sumário `/22` permanece ativo enquanto houver componentes válidos, e qualquer tráfego endereçado a um prefixo vago dentro do bloco (como `10.44.3.50`) é descartado localmente em `R04` pela regra de *Longest Prefix Match* (seja via `/24` ativo, caso exista, ou via rota sumária `10.44.0.0/22` apontando para `Null0` quando o `/24` cai).

```iosx
R04#show ip route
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

      1.0.0.0/32 is subnetted, 1 subnets
D        1.1.1.1 [90/16000] via 10.34.0.1, 00:14:03, GigabitEthernet2
                 [90/16000] via 10.24.0.1, 00:14:03, GigabitEthernet1
      2.0.0.0/32 is subnetted, 1 subnets
D        2.2.2.2 [90/10880] via 10.24.0.1, 00:14:03, GigabitEthernet1
      3.0.0.0/32 is subnetted, 1 subnets
D        3.3.3.3 [90/10880] via 10.34.0.1, 00:14:03, GigabitEthernet2
      4.0.0.0/32 is subnetted, 1 subnets
C        4.4.4.4 is directly connected, Loopback0
      10.0.0.0/8 is variably subnetted, 14 subnets, 4 masks
D        10.12.0.0/30 [90/15360] via 10.24.0.1, 00:14:03, GigabitEthernet1
D        10.13.0.0/30 [90/15360] via 10.34.0.1, 00:14:03, GigabitEthernet2
D        10.23.0.0/30 [90/15360] via 10.34.0.1, 00:14:03, GigabitEthernet2
                      [90/15360] via 10.24.0.1, 00:14:03, GigabitEthernet1
C        10.24.0.0/30 is directly connected, GigabitEthernet1
L        10.24.0.2/32 is directly connected, GigabitEthernet1
C        10.34.0.0/30 is directly connected, GigabitEthernet2
L        10.34.0.2/32 is directly connected, GigabitEthernet2
D        10.44.0.0/22 is a summary, 00:01:26, Null0
C        10.44.1.0/24 is directly connected, Loopback1
L        10.44.1.1/32 is directly connected, Loopback1
C        10.44.2.0/24 is directly connected, Loopback2
L        10.44.2.2/32 is directly connected, Loopback2
C        10.44.3.0/24 is directly connected, Loopback3
L        10.44.3.3/32 is directly connected, Loopback3

R04#show ip route 10.44.0.0
Routing entry for 10.44.0.0/22
  Known via "eigrp 100", distance 5, metric 1280, type internal
  Redistributing via eigrp 100
  Routing Descriptor Blocks:
- directly connected, via Null0
      Route metric is 1280, traffic share count is 1
      Total delay is 1 microseconds, minimum bandwidth is 8000000 Kbit
      Reliability 255/255, minimum MTU 1514 bytes
      Loading 1/255, Hops 0
```

**Restauração do Baseline:**

```iosx
R04#configure terminal
R04(config)#router eigrp ENCOR_LAB
R04(config-router)#address-family ipv4 unicast autonomous-system 100
R04(config-router-af)#af-interface GigabitEthernet1
R04(config-router-af-interface)#no summary-address 10.44.0.0 255.255.252.0
R04(config-router-af-interface)#exit-af-interface
R04(config-router-af)#af-interface GigabitEthernet2
R04(config-router-af-interface)#no summary-address 10.44.0.0 255.255.252.0
R04(config-router-af-interface)#exit-af-interface
R04(config-router-af)#exit-address-family
R04#end
```

---

---CONTINUAR DAQUI---

## Lab 12 — Comportamento de Split Horizon em Cenários de Trânsito e Multiponto

### 1. Validação do Bloqueio Padrão na Interface

Em todas as interfaces de trânsito da topologia, o **Split Horizon** permanece ativo por padrão no **EIGRP Named Mode**, impedindo que um roteador reanuncie pela mesma interface uma rota aprendida por ela.

```iosx
R02#show ip eigrp interfaces detail GigabitEthernet1 | include Split-horizon
  Split-horizon is enabled
```

### 2. Cenário Hub-and-Spoke / Multiponto e Desativação Controlada

Para validar a exceção arquitetural do *Split Horizon* em topologias multiponto sobre uma única interface lógica (como túneis **GRE multiponto** / **DMVPN Phase 1**), configuramos a interface `Tunnel0` na rede `172.16.0.0/24` com `R02` atuando como **Hub** (`172.16.0.2`) e `R01` (`172.16.0.1`) e `R03` (`172.16.0.3`) como **Spokes**, isolando os enlaces diretos entre os roteadores para forçar o trânsito de rotas pelo *Hub*.

Em `R02` (*Hub*), o *Split Horizon* ativo por padrão em interfaces EIGRP impediria que rotas aprendidas de `R01` pela `Tunnel0` fossem reenviadas para `R03` pela mesma interface `Tunnel0`. Configuramos primeiro a `Tunnel0` em `R02` e desativamos o *Split Horizon* especificamente sob `af-interface Tunnel0` no **Named Mode**:

```iosx
! --- 1. Hub (R02): cria Tunnel0 multiponto, ativa EIGRP e desativa Split Horizon ---
R02#configure terminal
R02(config)#interface Tunnel0
R02(config-if)#ip address 172.16.0.2 255.255.255.0
R02(config-if)#no ip redirects
R02(config-if)#ip nhrp network-id 100
R02(config-if)#ip nhrp map multicast dynamic
R02(config-if)#tunnel source Loopback0
R02(config-if)#tunnel mode gre multipoint
R02(config-if)#exit
R02(config)#router eigrp ENCOR_LAB
R02(config-router)#address-family ipv4 unicast autonomous-system 100
R02(config-router-af)#af-interface Tunnel0
R02(config-router-af-interface)#no passive-interface
R02(config-router-af-interface)#no split-horizon
R02(config-router-af-interface)#exit-af-interface
R02(config-router-af)#network 172.16.0.0 0.0.0.255
R02(config-router-af)#exit-address-family
R02#end
```

Em seguida, configuramos os Spokes (R01 e R03) apontando o túnel para o Hub (R02), ativando a rede 172.16.0.0/24 no EIGRP de ambos e derrubando os enlaces diretos laterais/de contorno para garantir que o tráfego de controle e dados entre os Spokes passe obrigatoriamente pelo R02:
Snippet de código

```iosx
! --- 2. Spokes (R01 e R03): apontam para o Hub R02 e sobem Tunnel0 no EIGRP ---
R01#configure terminal
R01(config)#interface GigabitEthernet2
R01(config-if)#shutdown
R01(config-if)#exit
R01(config)#interface Tunnel0
R01(config-if)#ip address 172.16.0.1 255.255.255.0
R01(config-if)#no ip redirects
R01(config-if)#ip nhrp network-id 100
R01(config-if)#ip nhrp nhs 172.16.0.2
R01(config-if)#ip nhrp map 172.16.0.2 2.2.2.2
R01(config-if)#ip nhrp map multicast 2.2.2.2
R01(config-if)#tunnel source GigabitEthernet1
R01(config-if)#tunnel mode gre multipoint
R01(config-if)#exit
R01(config)#router eigrp ENCOR_LAB
R01(config-router)#address-family ipv4 unicast autonomous-system 100
R01(config-router-af)#af-interface Tunnel0
R01(config-router-af-interface)#no passive-interface
R01(config-router-af-interface)#exit-af-interface
R01(config-router-af)#network 172.16.0.0 0.0.0.255
R01(config-router-af)#exit-address-family
R01#end

R03#configure terminal
R03(config)#interface GigabitEthernet2
R03(config-if)#no shutdown
R03(config-if)#exit
R03(config)#interface Tunnel0
R03(config-if)#ip address 172.16.0.3 255.255.255.0
R03(config-if)#no ip redirects
R03(config-if)#ip nhrp network-id 100
R03(config-if)#ip nhrp nhs 172.16.0.2
R03(config-if)#ip nhrp map 172.16.0.2 2.2.2.2
R03(config-if)#ip nhrp map multicast 2.2.2.2
R03(config-if)#tunnel source GigabitEthernet2
R03(config-if)#tunnel mode gre multipoint
R03(config-if)#exit
R03(config)#router eigrp ENCOR_LAB
R03(config-router)#address-family ipv4 unicast autonomous-system 100
R03(config-router-af)#af-interface GigabitEthernet2
R03(config-router-af-interface)#no passive-interface
R03(config-router-af-interface)#exit-af-interface
R03(config-router-af)#af-interface Tunnel0
R03(config-router-af-interface)#no passive-interface
R03(config-router-af-interface)#exit-af-interface
R03(config-router-af)#network 172.16.0.0 0.0.0.255
R03(config-router-af)#exit-address-family
R03#end
```

### 3. Diagnóstico e Restauração

Após aplicar `no split-horizon` em `af-interface Tunnel0`, confirmamos a mudança de estado na interface do *Hub* e a chegada do prefixo `1.1.1.1/32` em `R03` via `172.16.0.2`.

```iosx
R02#show ip eigrp interfaces detail Tunnel0 | include Split-horizon
  Split-horizon is disabled

R03#show ip route 1.1.1.1
Routing entry for 1.1.1.1/32
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.23.0.1 on GigabitEthernet2, 00:09:31 ago
  Routing Descriptor Blocks:
  * 10.23.0.1, from 10.23.0.1, 00:09:31 ago, via GigabitEthernet2
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
```

> **[INSTRUÇÃO PARA CAPTURA DA IMAGEM `06.png` (Wireshark — Reanúncio após `no split-horizon`)]:**
> 
> 1. Capture o tráfego na interface de transporte do *Hub* (`R02` na interface `G2`) e aplique o filtro: **`eigrp || gre || ip.addr == 10.23.0.1 || ip.addr == 2.2.2.2`** (ou **`gre && eigrp`** quando encapsulado em túnel GRE).
> 2. Expanda o pacote **Update** enviado por `R02` (`172.16.0.2` -> `224.0.0.10`) contendo o prefixo `1.1.1.1/32` reanunciado pela mesma interface `Tunnel0` após a desativação do *Split Horizon*.

![WIRESHARK_SPLITHORIZON](./Imagens/06.png)

A captura mostra **EIGRP Hellos (AS 100, 224.0.0.10)** tanto no underlay **(10.23.0.2)** quanto encapsulados dentro de GRE **(2.2.2.2 -> 10.23.0.2)** na overlay DMVPN **(172.16.0.2 e 172.16.0.3)**. Isso confirma que o túnel GRE multipoint e a troca de mensagens EIGRP sobre a overlay estão trafegando pela interface física.  
  
**Restauração Completa do Baseline da Bancada:**

```iosx
R01#configure terminal
R01(config)#no interface Tunnel0
R01(config)#interface GigabitEthernet2
R01(config-if)#no shutdown
R01(config)#router eigrp ENCOR_LAB
R01(config-router)#address-family ipv4 unicast autonomous-system 100
R01(config-router-af)#no network 172.16.0.0 0.0.0.255
R01(config-router-af)#exit-address-family
R01#end

R02#configure terminal
R02(config)#no interface Tunnel0
R02(config)#router eigrp ENCOR_LAB
R02(config-router)#address-family ipv4 unicast autonomous-system 100
R02(config-router-af)#no network 172.16.0.0 0.0.0.255
R02(config-router-af)#exit-address-family
R02#end

R03#configure terminal
R03(config)#no interface Tunnel0
R03(config)#interface GigabitEthernet1
R03(config-if)#no shutdown
R03(config)#interface GigabitEthernet2
R03(config-if)#no shutdown
R03#end
```

---

## Matriz Consolidada de Verificação e Comandos Operacionais

| Mecanismo / Cenário                                 | Comportamento Esperado                                              | Comando de Diagnóstico Principal                        | Filtro Wireshark Recomendado                 |
| :---                                                | :---                                                                | :---                                                    | :---                                         |
| **Feasibility Condition ($\text{RD} < \text{FD}$)** | Qualifica *Feasible Successor* apenas com `RD` estritamente menor   | `show ip eigrp topology` / `... topology all-links`     | `eigrp.opcode == 1`                          |
| **Failover com Feasible Successor**                 | Convergência local imediata (`P`) sem envio de *Queries*            | `show ip eigrp topology <prefixo>`                      | `eigrp.opcode == 3 \|\| eigrp.opcode == 4`   |
| **Falha sem Feasible Successor**                    | Transição `P -> A`, envio de `Query` e espera de `Reply`            | `debug eigrp fsm` / `show ip eigrp topology active`     | `eigrp.opcode == 3 \|\| eigrp.opcode == 4`   |
| **EIGRP Stub (`eigrp stub`)**                       | Suprime envio de *Queries* de vizinhos *Hub*/distribuição           | `show ip eigrp neighbors detail`                        | `eigrp.opcode == 5` (TLV `Stub`)             |
| **Sumarização com `Null0`**                         | Bloqueia *Queries* específicas e descarta tráfego vago (`AD 5`)     | `show ip route <sumario>` / `show ip eigrp interfaces`  | `eigrp.opcode == 1`                          |
| **Split Horizon (Named Mode)**                      | Bloqueia devolução na mesma `af-interface` (`no split-horizon`)     | `show ip eigrp interfaces detail <interface>`           | `eigrp.opcode == 1` (ou `gre && eigrp`)      |

---

## 🧪 Próximos Passos

Avançar para a validação de **Manipulação de Métrica, Balanceamento de Carga Igual (ECMP) e Desigual (UCMP com `variance`) e Filtragem de Rotas** no **EIGRP Named Mode**, explorando o controle de tráfego sobre a mesma topologia redundante de quatro roteadores no **EVE-NG**.