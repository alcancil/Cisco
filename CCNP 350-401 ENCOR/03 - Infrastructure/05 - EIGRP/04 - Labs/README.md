# Guia Prático Completo de Laboratórios EIGRP — CCNP ENCOR (350-401)

Este roteiro consolida **5 laboratórios progressivos** (do básico de ativação e IPv6 até o troubleshooting avançado de DUAL, *Variance* e *Queries*) desenhados para validar na prática toda a base teórica do **EIGRP** (Capítulo 7 do *Official Cert Guide*), preparando o terreno para os comparativos contra o OSPF no tópico **3.2.a** do blueprint.

---

- [Guia Prático Completo de Laboratórios EIGRP — CCNP ENCOR (350-401)](#guia-prático-completo-de-laboratórios-eigrp--ccnp-encor-350-401)
  - [Visão Geral dos Laboratórios](#visão-geral-dos-laboratórios)
  - [🧪 Lab 00: Eigrp IPv4 - Ativação, Classic Mode e Verificação Base](#-lab-00-eigrp-ipv4---ativação-classic-mode-e-verificação-base)
    - [1. Topologia Base](#1-topologia-base)
    - [2. Bloco A: Ativação no Classic Mode (R1 e R2)](#2-bloco-a-ativação-no-classic-mode-r1-e-r2)
      - [Ativação, Wildcard Mask e `passive-interface default` no EIGRP (Classic Mode)](#ativação-wildcard-mask-e-passive-interface-default-no-eigrp-classic-mode)
  - [🧪 Lab 01: Eigrp IPv4 - Ativação, Sintaxe Moderna (Named Mode) e Verificação Base](#-lab-01-eigrp-ipv4---ativação-sintaxe-moderna-named-mode-e-verificação-base)
    - [1. Topologia Base (Reaproveitada)](#1-topologia-base-reaproveitada)
    - [2. Bloco A: Ativação no Named Mode (R01, R02 e R03)](#2-bloco-a-ativação-no-named-mode-r01-r02-e-r03)
      - [Ativação, Wildcard Mask e `passive-interface default` no EIGRP (Named Mode)](#ativação-wildcard-mask-e-passive-interface-default-no-eigrp-named-mode)
  - [🧪 Lab 02: Eigrp IPv6 - Ativação, Classic Mode e Verificação Base](#-lab-02-eigrp-ipv6---ativação-classic-mode-e-verificação-base)
    - [1. Topologia Base IPv6 (Reaproveitada)](#1-topologia-base-ipv6-reaproveitada)
    - [2. Bloco A: Ativação no Classic Mode IPv6 (R01, R02 e R03)](#2-bloco-a-ativação-no-classic-mode-ipv6-r01-r02-e-r03)
  - [🧪 Lab 03: Eigrp IPv6 - Ativação, Named Mode e Verificação Base](#-lab-03-eigrp-ipv6---ativação-named-mode-e-verificação-base)
    - [1. Topologia Base IPv6 (Reaproveitada)](#1-topologia-base-ipv6-reaproveitada-1)
    - [2. Bloco A: Ativação no Named Mode IPv6 (R01, R02 e R03)](#2-bloco-a-ativação-no-named-mode-ipv6-r01-r02-e-r03)
  - [Revisão Rápida de Comandos EIGRP (IPv4 e IPv6)](#revisão-rápida-de-comandos-eigrp-ipv4-e-ipv6)

---

## Visão Geral dos Laboratórios

| Lab        | Vínculo Teórico             | Topologia Base            | Foco Principal de Validação                                                                                                                                      |
| :---       | :---                        | :---                      | :---                                                                                                                                                             |
| **Lab 00** | **EIGRP IPv4 Classic Mode** | Linha (`R01 — R02 — R03`) | Ativação do zero (**Classic**), `router-id`, `passive-interface default` com `no passive-interface` e validação de interfaces, topologia, vizinhos e protocolos. |
| **Lab 01** | **EIGRP IPv4 Named Mode**   | Linha (`R01 — R02 — R03`) | Ativação do zero (**Named Mode**), *address-family*, *af-interface*, *Wide Metrics* (64 bits), `router-id`, `passive-interface` e validação completa.            |
| **Lab 02** | **EIGRP IPv6 Classic Mode** | Linha (`R01 — R02 — R03`) | Ativação do EIGRPv6 (**Classic**), *Link-Local* next-hop, `no shutdown` no processo clássico, `passive-interface` e ausência do comando `network`.               |
| **Lab 03** | **EIGRP IPv6 Named Mode**   | Linha (`R01 — R02 — R03`) | Ativação do EIGRPv6 (**Named Mode**), *Link-Local* next-hop, *Wide Metrics* (64 bits), `passive-interface` e ausência do comando `network`.                      |

---

## 🧪 Lab 00: Eigrp IPv4 - Ativação, Classic Mode e Verificação Base

**Objetivo:** Revisar a ativação correta do EIGRP for IPv4 do zero no *Classic Mode*, configurar `router-id`, `passive-interface default` com reativação por interface (`no passive-interface`) e validar interfaces, topologia, vizinhança e parâmetros operacionais antes de avançar para os cenários de troubleshooting.

### 1. Topologia Base

Conecte 3 roteadores em linha (utilizando as interfaces do CSR1000v):

- `R01 (Gi1)` $\leftrightarrow$ `R02 (Gi1)`: Rede `10.1.12.0/24` (`10.1.12.1` e `10.1.12.2`)
- `R02 (Gi2)` $\leftrightarrow$ `R03 (Gi2)`: Rede `10.1.23.0/24` (`10.1.23.1` e `10.1.23.2`)
- `R01 (Loopback0)`: `10.1.1.1/24` (Simulando uma LAN interna sem vizinhos EIGRP)
- `R02 (Loopback0)`: `10.2.2.2/24` (Simulando uma LAN interna sem vizinhos EIGRP)
- `R03 (Loopback0)`: `10.3.3.3/24` (Simulando uma LAN interna sem vizinhos EIGRP)

![TOPOLOGIA](./Imagens/01.png)

### 2. Bloco A: Ativação no Classic Mode (R1 e R2)

*O modo clássico em IPv4 exige wildcard masks no comando `network` e separa a configuração do processo IPv4 (`router eigrp <AS>`) da configuração de IPv6.* Então vamos ativar o **EIGRP** em IPv4 primeiro.

#### Ativação, Wildcard Mask e `passive-interface default` no EIGRP (Classic Mode)

No EIGRP em *Classic Mode*, a ativação do protocolo ocorre em dois momentos: primeiro você inicializa o processo sob um *Autonomous System* (`router eigrp <AS>`) e define o `router-id`, e depois utiliza comandos `network` para habilitar o EIGRP nas interfaces cujos endereços IP correspondem às sub-redes indicadas. O parâmetro `0.0.0.255` é a *wildcard mask* para uma máscara `/24` (`255.255.255.0`), calculada subtraindo a máscara de sub-rede de `255.255.255.255` (`255.255.255.255 - 255.255.255.0 = 0.0.0.255`), onde `0` exige correspondência exata do bit e `1` ignora o bit.  
  
Na prática de produção e em laboratórios mais limpos, usar `passive-interface default` dentro do processo EIGRP bloqueia o envio e recebimento de pacotes *Hello* em todas as interfaces por padrão, impedindo adjacências indesejadas em redes internas ou *loopbacks* (enquanto ainda permite anunciar os prefixos). Em seguida, você aplica `no passive-interface <interface>` apenas nos enlaces que realmente precisam formar vizinhança EIGRP.

**Em R1:**

```ios
!
! CONFIGURACAO GERAL
!
ena
conf t
hostname R01
interface GigabitEthernet 1
 ip address 10.1.12.1 255.255.255.0
 no shutdown
 exit
interface Loopback 0
 ip address 10.1.1.1 255.255.255.0
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP (ATIVACAO DO PROCESSO E INTERFACES)
!
router eigrp 100
 ! Ativa o processo EIGRP AS 100 e fixa o Router ID
 eigrp router-id 1.1.1.1
 ! Mantem todas as interfaces passivas por padrao (Loopback0 fica sem Hello)
 passive-interface default
 ! Reativa o envio de Hellos apenas na interface voltada para R02
 no passive-interface GigabitEthernet 1
 ! Habilita o EIGRP nas interfaces que possuem IPs dentro dessas sub-redes /24 (wildcard 0.0.0.255)
 network 10.1.1.0 0.0.0.255
 network 10.1.12.0 0.0.0.255
 end
wr
```

- Vamos validar se o Eigrp foi aplicado na Interface corretamente com o comando: **`show ip eigrp interfaces`**

```ios
R01#show ip eigrp interfaces
EIGRP-IPv4 Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      0        0/0       0/0           0       0/0            0           0
R01#
*Nov 27 11:43:52.089: %PNP-6-PNP_DISCOVERY_STOPPED: PnP Discovery stopped (Startup Config Present)
```

- Vamos verificar a topologia do Eigrp com o comando **`show ip eigrp topology`**

```ios
R01#show ip eigrp topology
EIGRP-IPv4 Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.1.12.0/24, 1 successors, FD is 2816
        via Connected, GigabitEthernet1
P 10.1.1.0/24, 1 successors, FD is 128256
        via Connected, Loopback0

R01#
```

**Em R2 :**

```ios
!
! CONFIGURACAO GERAL
!
ena
conf t
hostname R02
interface GigabitEthernet 1
 ip address 10.1.12.2 255.255.255.0
 no shutdown
 exit
interface GigabitEthernet 2
 ip address 10.1.23.1 255.255.255.0
 no shutdown
 exit
interface Loopback 0
 ip address 10.2.2.2 255.255.255.0
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP (ATIVACAO DO PROCESSO E INTERFACES)
!
router eigrp 100
 ! Ativa o processo EIGRP AS 100 e fixa o Router ID
 eigrp router-id 2.2.2.2
 ! Deixa todas as interfaces passivas por padrao (Loopback0 permanece sem Hello)
 passive-interface default
 ! Reativa o EIGRP/Hellos apenas nas duas interfaces fisicas que formam vizinhanca
 no passive-interface GigabitEthernet 1
 no passive-interface GigabitEthernet 2
 ! Ativa o protocolo nas interfaces das sub-redes /24 correspondentes (wildcard 0.0.0.255)
 network 10.1.12.0 0.0.0.255
 network 10.1.23.0 0.0.0.255
 end
wr
```

- Vamos validar se o Eigrp foi aplicado na Interface corretamente com o comando: **`show ip eigrp interfaces`**

```ios
R02#show ip eigrp interfaces
EIGRP-IPv4 Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      1        0/0       0/0        1596       0/0         7980           0
Gi2                      0        0/0       0/0           0       0/0            0           0
R02#
```

- Vamos verificar a topologia do Eigrp com o comando **`show ip eigrp topology`**

```ios
R02#show ip eigrp topology
EIGRP-IPv4 Topology Table for AS(100)/ID(2.2.2.2)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.1.12.0/24, 1 successors, FD is 2816
        via Connected, GigabitEthernet1
P 10.1.23.0/24, 1 successors, FD is 2816
        via Connected, GigabitEthernet2
P 10.1.1.0/24, 1 successors, FD is 130816
        via 10.1.12.1 (130816/128256), GigabitEthernet1

R02#
```

**Em R3 :**

```ios
!
! CONFIGURACAO GERAL
!
ena
conf t
hostname R03
interface GigabitEthernet 2
 ip address 10.1.23.2 255.255.255.0
 no shutdown
 exit
interface loopback 0
 ip address 10.3.3.3 255.255.255.0
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP (ATIVACAO DO PROCESSO E INTERFACES)
!
router eigrp 100
 ! Ativa o processo EIGRP AS 100 e fixa o Router ID
 eigrp router-id 3.3.3.3
 ! Coloca todas as interfaces em modo passivo por padrao (Loopback0 sem vizinhos)
 passive-interface default
 ! Reativa o envio de Hellos apenas na interface conectada a R02
 no passive-interface GigabitEthernet 2
 ! Habilita o EIGRP nas interfaces que pertencem as sub-redes /24 (wildcard 0.0.0.255)
 network 10.3.3.0 0.0.0.255
 network 10.1.23.0 0.0.0.255
 end
wr
```

- Vamos validar se o Eigrp foi aplicado na Interface corretamente com o comando: **`show ip eigrp interfaces`**

```ios
R03#show ip eigrp interfaces
EIGRP-IPv4 Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi2                      1        0/0       0/0           3       0/0           50           0
R03#
```

- Vamos verificar a topologia do Eigrp com o comando **`show ip eigrp topology`**

```ios
R03#show ip eigrp topology
EIGRP-IPv4 Topology Table for AS(100)/ID(3.3.3.3)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.1.12.0/24, 1 successors, FD is 3072
        via 10.1.23.1 (3072/2816), GigabitEthernet2
P 10.1.23.0/24, 1 successors, FD is 2816
        via Connected, GigabitEthernet2
P 10.3.3.0/24, 1 successors, FD is 128256
        via Connected, Loopback0
P 10.1.1.0/24, 1 successors, FD is 131072
        via 10.1.23.1 (131072/130816), GigabitEthernet2

R03#
```

**Validação das configurações:**

- Em `R01`, `R02` e `R03` rode `show ip eigrp neighbors` e confirme a vizinhança ativa.

**R01:**

```ios
R01#show ip eigrp neighbors
EIGRP-IPv4 Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.1.12.2               Gi1                      13 00:08:59    2   100  0  6
R01#
```

**R02:**

```ios
R02#show ip eigrp neighbors
EIGRP-IPv4 Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   10.1.23.2               Gi2                      13 00:05:41 1596  5000  0  3
0   10.1.12.1               Gi1                      12 00:09:35 1276  5000  0  4
R02#
```

**R03:**

```ios
EIGRP-IPv4 Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.1.23.1               Gi2                      11 00:06:24    3   100  0  7
R03#
```

Com isso, conseguimos comprovar a vizinhança Eigrp entre os 3 roteadores.

- Rode `show ip protocols` verifique o `Router-ID`, as redes anunciadas e os parâmeros **`k`** que estão na configuração padrão.

**R01:**

```ios
R01#show ip protocols
*** IP Routing is NSF aware ***

Routing Protocol is "application"
  Sending updates every 0 seconds
  Invalid after 0 seconds, hold down 0, flushed after 0
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Maximum path: 32
  Routing for Networks:
  Routing Information Sources:
    Gateway         Distance      Last Update
  Distance: (default is 4)

Routing Protocol is "eigrp 100"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Default networks flagged in outgoing updates
  Default networks accepted from incoming updates
  EIGRP-IPv4 Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0
    Soft SIA disabled
    NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
    Router-ID: 1.1.1.1
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1

  Automatic Summarization: disabled
  Maximum path: 4
  Routing for Networks:
    10.1.1.0/24
    10.1.12.0/24
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.1.12.2             90      00:08:56
  Distance: internal 90 external 170

R01#
```

**R02:**

```ios
R02#show ip protocols
*** IP Routing is NSF aware ***

Routing Protocol is "application"
  Sending updates every 0 seconds
  Invalid after 0 seconds, hold down 0, flushed after 0
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Maximum path: 32
  Routing for Networks:
  Routing Information Sources:
    Gateway         Distance      Last Update
  Distance: (default is 4)

Routing Protocol is "eigrp 100"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Default networks flagged in outgoing updates
  Default networks accepted from incoming updates
  EIGRP-IPv4 Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0
    Soft SIA disabled
    NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
    Router-ID: 2.2.2.2
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1

  Automatic Summarization: disabled
  Maximum path: 4
  Routing for Networks:
    10.1.12.0/24
    10.1.23.0/24
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.1.12.1             90      00:12:38
    10.1.23.2             90      00:12:33
  Distance: internal 90 external 170

R02#
```

**R03:**

```ios
R03#show ip protocols
*** IP Routing is NSF aware ***

Routing Protocol is "application"
  Sending updates every 0 seconds
  Invalid after 0 seconds, hold down 0, flushed after 0
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Maximum path: 32
  Routing for Networks:
  Routing Information Sources:
    Gateway         Distance      Last Update
  Distance: (default is 4)

Routing Protocol is "eigrp 100"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Default networks flagged in outgoing updates
  Default networks accepted from incoming updates
  EIGRP-IPv4 Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0
    Soft SIA disabled
    NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
    Router-ID: 3.3.3.3
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1

  Automatic Summarization: disabled
  Maximum path: 4
  Routing for Networks:
    10.1.23.0/24
    10.3.3.0/24
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.1.23.1             90      00:13:13
  Distance: internal 90 external 170

R03#
```

Com isso, conseguimos revisar rapidamente como ativar e configurar o **EIGRP** no modo tradicional (*Classic Mode*).

## 🧪 Lab 01: Eigrp IPv4 - Ativação, Sintaxe Moderna (Named Mode) e Verificação Base

**Objetivo:** Revisar a ativação correta do EIGRP for IPv4 do zero no *Named Mode* (sintaxe hierárquica moderna com *address-family*, *af-interface* e *Wide Metrics* de 64 bits), configurar `router-id`, `passive-interface default` com reativação por interface (`no passive-interface`) e validar interfaces, topologia, vizinhança e parâmetros operacionais antes de avançar para os cenários de troubleshooting.

### 1. Topologia Base (Reaproveitada)

Conecte 3 roteadores em linha (utilizando as interfaces do CSR1000v):

- `R01 (Gi1)` $\leftrightarrow$ `R02 (Gi1)`: Rede `10.1.12.0/24` (`10.1.12.1` e `10.1.12.2`)
- `R02 (Gi2)` $\leftrightarrow$ `R03 (Gi2)`: Rede `10.1.23.0/24` (`10.1.23.1` e `10.1.23.2`)
- `R01 (Loopback0)`: `10.1.1.1/24` (Simulando uma LAN interna sem vizinhos EIGRP)
- `R02 (Loopback0)`: `10.2.2.2/24` (Simulando uma LAN interna sem vizinhos EIGRP)
- `R03 (Loopback0)`: `10.3.3.3/24` (Simulando uma LAN interna sem vizinhos EIGRP)

![TOPOLOGIA](./Imagens/01.png)

### 2. Bloco A: Ativação no Named Mode (R01, R02 e R03)

No *Named Mode*, toda a configuração do EIGRP fica centralizada sob uma instância nomeada (`router eigrp <NOME>`), dividindo-se em `address-family ipv4 unicast autonomous-system <AS>`, `af-interface` (para ajustes específicos de interface, como modo passivo) e `topology` (para parâmetros de tabela/métricas/balanceamento). Além disso, o *Named Mode* habilita por padrão as **Wide Metrics (64 bits)**, mantendo o comando `network <rede> <wildcard>` para IPv4 — onde `0.0.0.255` corresponde a uma máscara `/24` (`255.255.255.255 - 255.255.255.0 = 0.0.0.255`, com `0` exigindo *match* exato e `1` ignorando o bit).

Para manter a borda e interfaces internas protegidas contra adjacências indesejadas, aplicamos `passive-interface default` dentro de `af-interface default` e reativamos apenas os enlaces físicos (`no passive-interface`) que realmente precisam trocar pacotes *Hello* e formar vizinhança EIGRP.

#### Ativação, Wildcard Mask e `passive-interface default` no EIGRP (Named Mode)

**Em R01:**

```ios
!
! CONFIGURACAO GERAL
!
ena
conf t
hostname R01
interface GigabitEthernet 1
 ip address 10.1.12.1 255.255.255.0
 no shutdown
 exit
interface Loopback 0
 ip address 10.1.1.1 255.255.255.0
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP (NAMED MODE - AS 100)
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  eigrp router-id 1.1.1.1
  af-interface default
   passive-interface
   exit-af-interface
  af-interface GigabitEthernet 1
   no passive-interface
   exit-af-interface
  network 10.1.1.0 0.0.0.255
  network 10.1.12.0 0.0.0.255
  exit-address-family
 end
wr
```

- Vamos validar se o EIGRP foi aplicado na interface corretamente com o comando: **`show ip eigrp interfaces`** (ou **`show eigrp address-family ipv4 interfaces`**)

```ios
R01#show eigrp address-family ipv4 interfaces
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      0        0/0       0/0           0       0/0            0           0
R01#
```

- Vamos verificar a topologia do EIGRP com o comando: **`show ip eigrp topology`** (ou **`show eigrp address-family ipv4 topology`**)

```ios
R01#show eigrp address-family ipv4 topology
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.1.12.0/24, 1 successors, FD is 1310720
        via Connected, GigabitEthernet1
P 10.1.1.0/24, 1 successors, FD is 163840
        via Connected, Loopback0

R01#
```

**Em R02:**

```ios
!
! CONFIGURACAO GERAL
!
ena
conf t
hostname R02
interface GigabitEthernet 1
 ip address 10.1.12.2 255.255.255.0
 no shutdown
 exit
interface GigabitEthernet 2
 ip address 10.1.23.1 255.255.255.0
 no shutdown
 exit
interface Loopback 0
 ip address 10.2.2.2 255.255.255.0
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP (NAMED MODE - AS 100)
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  eigrp router-id 2.2.2.2
  af-interface default
   passive-interface
   exit-af-interface
  af-interface GigabitEthernet 1
   no passive-interface
   exit-af-interface
  af-interface GigabitEthernet 2
   no passive-interface
   exit-af-interface
  network 10.1.12.0 0.0.0.255
  network 10.1.23.0 0.0.0.255
  exit-address-family
 end
wr
```

- Vamos validar se o EIGRP foi aplicado nas interfaces corretamente com o comando: **`show ip eigrp interfaces`**

```ios
R02#show ip eigrp interfaces
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      1        0/0       0/0           3       0/0           50           0
Gi2                      0        0/0       0/0           0       0/0            0           0
R02#
```

- Vamos verificar a topologia do EIGRP com o comando: **`show ip eigrp topology`**

```ios
R02#show ip eigrp topology
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(2.2.2.2)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.1.12.0/24, 1 successors, FD is 1310720
        via Connected, GigabitEthernet1
P 10.1.23.0/24, 1 successors, FD is 1310720
        via Connected, GigabitEthernet2
P 10.1.1.0/24, 1 successors, FD is 1392640
        via 10.1.12.1 (1392640/163840), GigabitEthernet1

R02#
```

**Em R03:**

```ios
!
! CONFIGURACAO GERAL
!
ena
conf t
hostname R03
interface GigabitEthernet 2
 ip address 10.1.23.2 255.255.255.0
 no shutdown
 exit
interface Loopback 0
 ip address 10.3.3.3 255.255.255.0
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP (NAMED MODE - AS 100)
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  eigrp router-id 3.3.3.3
  af-interface default
   passive-interface
   exit-af-interface
  af-interface GigabitEthernet 2
   no passive-interface
   exit-af-interface
  network 10.3.3.0 0.0.0.255
  network 10.1.23.0 0.0.0.255
  exit-address-family
 end
wr
```

- Vamos validar se o EIGRP foi aplicado na interface corretamente com o comando: **`show ip eigrp interfaces`**

```ios
R03#show ip eigrp interfaces
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi2                      1        0/0       0/0           1       0/0           50           0
R03#
```

- Vamos verificar a topologia do EIGRP com o comando: **`show ip eigrp topology`**

```ios
R03#show ip eigrp topology
EIGRP-IPv4 VR(ENCOR_LAB) Topology Table for AS(100)/ID(3.3.3.3)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.1.12.0/24, 1 successors, FD is 1966080
        via 10.1.23.1 (1966080/1310720), GigabitEthernet2
P 10.1.23.0/24, 1 successors, FD is 1310720
        via Connected, GigabitEthernet2
P 10.3.3.0/24, 1 successors, FD is 163840
        via Connected, Loopback0
P 10.1.1.0/24, 1 successors, FD is 2048000
        via 10.1.23.1 (2048000/1392640), GigabitEthernet2

R03#
```

**Validação das configurações:**

- Em `R01`, `R02` e `R03`, rode `show ip eigrp neighbors` (ou `show eigrp address-family ipv4 neighbors`) e confirme a vizinhança ativa.

**R01:**

```ios
R01#show eigrp address-family ipv4 neighbors
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.1.12.2               Gi1                      14 00:06:17 1273  5000  0  6
R01#
```

**R02:**

```ios
R02#show eigrp address-family ipv4 neighbors
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   10.1.23.2               Gi2                      13 00:02:21 1596  5000  0  3
0   10.1.12.1               Gi1                      14 00:06:50    1   100  0  4
R02#
```

**R03:**

```ios
R03#show eigrp address-family ipv4 neighbors
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.1.23.1               Gi2                      12 00:03:00    1   100  0  7
R03#
```

Com isso, conseguimos comprovar a vizinhança EIGRP entre os 3 roteadores.

- Rode `show ip protocols` e verifique o `Router-ID`, as redes anunciadas e os parâmetros **`k`** que estão na configuração padrão.

**R01:**

```ios
R01#show ip protocols
*** IP Routing is NSF aware ***

Routing Protocol is "application"
  Sending updates every 0 seconds
  Invalid after 0 seconds, hold down 0, flushed after 0
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Maximum path: 32
  Routing for Networks:
  Routing Information Sources:
    Gateway         Distance      Last Update
  Distance: (default is 4)

Routing Protocol is "eigrp 100"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Default networks flagged in outgoing updates
  Default networks accepted from incoming updates
  EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0 K6=0
    Metric rib-scale 128
    Metric version 64bit
    Soft SIA disabled
    NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
    Router-ID: 1.1.1.1
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1
      Total Prefix Count: 4
      Total Redist Count: 0

  Automatic Summarization: disabled
  Maximum path: 4
  Routing for Networks:
    10.1.1.0/24
    10.1.12.0/24
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.1.12.2             90      00:03:36
  Distance: internal 90 external 170

R01#
```

**R02:**

```ios
R02#show ip protocols
*** IP Routing is NSF aware ***

Routing Protocol is "application"
  Sending updates every 0 seconds
  Invalid after 0 seconds, hold down 0, flushed after 0
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Maximum path: 32
  Routing for Networks:
  Routing Information Sources:
    Gateway         Distance      Last Update
  Distance: (default is 4)

Routing Protocol is "eigrp 100"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Default networks flagged in outgoing updates
  Default networks accepted from incoming updates
  EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0 K6=0
    Metric rib-scale 128
    Metric version 64bit
    Soft SIA disabled
    NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
    Router-ID: 2.2.2.2
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1
      Total Prefix Count: 4
      Total Redist Count: 0

  Automatic Summarization: disabled
  Maximum path: 4
  Routing for Networks:
    10.1.12.0/24
    10.1.23.0/24
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.1.12.1             90      00:04:12
    10.1.23.2             90      00:04:07
  Distance: internal 90 external 170

R02#
```

**R03:**

```ios
R03#show ip protocols
*** IP Routing is NSF aware ***

Routing Protocol is "application"
  Sending updates every 0 seconds
  Invalid after 0 seconds, hold down 0, flushed after 0
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Maximum path: 32
  Routing for Networks:
  Routing Information Sources:
    Gateway         Distance      Last Update
  Distance: (default is 4)

Routing Protocol is "eigrp 100"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Default networks flagged in outgoing updates
  Default networks accepted from incoming updates
  EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0 K6=0
    Metric rib-scale 128
    Metric version 64bit
    Soft SIA disabled
    NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
    Router-ID: 3.3.3.3
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1
      Total Prefix Count: 4
      Total Redist Count: 0

  Automatic Summarization: disabled
  Maximum path: 4
  Routing for Networks:
    10.1.23.0/24
    10.3.3.0/24
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.1.23.1             90      00:04:55
  Distance: internal 90 external 170

R03#
```

Com isso, conseguimos revisar como ativar e configurar o **EIGRP** no **Named Mode** com `address-family`, `af-interface` e controle de interfaces passivas (`passive-interface` / `no passive-interface`), mantendo a validação completa de vizinhança, topologia e parâmetros do protocolo.

## 🧪 Lab 02: Eigrp IPv6 - Ativação, Classic Mode e Verificação Base

**Objetivo:** Revisar a ativação correta do EIGRP para IPv6 do zero no *Classic Mode*.

### 1. Topologia Base IPv6 (Reaproveitada)

Conecte 3 roteadores em linha (utilizando as interfaces do CSR1000v):

- `R01 (Gi1)` $\leftrightarrow$ `R02 (Gi1)`: Rede `2001:DB8:0:12::/64` (`2001:DB8:0:12::1` e `2001:DB8:0:12::2`) + Link-Local `FE80::1` e `FE80::2`
- `R02 (Gi2)` $\leftrightarrow$ `R03 (Gi2)`: Rede `2001:DB8:0:23::/64` (`2001:DB8:0:23::1` e `2001:DB8:0:23::2`) + Link-Local `FE80::2` e `FE80::3`
- `R01 (Loopback0)`: `2001:DB8:0:1::1/64` (Simulando uma LAN interna sem vizinhos EIGRP)
- `R02 (Loopback0)`: `2001:DB8:0:2::2/64` (Simulando uma LAN interna sem vizinhos EIGRP)
- `R03 (Loopback0)`: `2001:DB8:0:3::3/64` (Simulando uma LAN interna sem vizinhos EIGRP)

![TOPOLOGIA](./Imagens/02.png)

### 2. Bloco A: Ativação no Classic Mode IPv6 (R01, R02 e R03)

No EIGRP for IPv6 em *Classic Mode*, a ativação ocorre habilitando o encaminhamento unicast IPv6 (`ipv6 unicast-routing`), criando o processo `ipv6 router eigrp <AS>` (que nasce em estado `shutdown` por padrão e exige `no shutdown` para subir), definindo um `eigrp router-id` de 32 bits (formato IPv4) e habilitando o protocolo **diretamente em cada interface** com `ipv6 eigrp <AS>` — pois **não existe** comando `network` nem *wildcard mask* para IPv6.

Para impedir adjacências indesejadas em redes internas ou *loopbacks* (enquanto ainda permite anunciar os prefixos), usamos `passive-interface default` dentro de `ipv6 router eigrp <AS>` e aplicamos `no passive-interface <interface>` apenas nos enlaces que realmente precisam trocar *Hellos* (`FF02::A`) e formar vizinhança via endereços *Link-Local* (`FE80::/10`).

**Em R01:**

```ios
!
! CONFIGURACAO GERAL IPv6
!
ena
conf t
hostname R01
ipv6 unicast-routing
!
interface GigabitEthernet 1
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:0:12::1/64
 ipv6 eigrp 100
 no shutdown
 exit
!
interface Loopback 0
 ipv6 address 2001:DB8:0:1::1/64
 ipv6 eigrp 100
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP IPv6 (CLASSIC MODE - AS 100)
!
ipv6 router eigrp 100
 ! Fixa o Router ID de 32 bits obrigatorio no EIGRPv6
 eigrp router-id 1.1.1.1
 ! Mantem todas as interfaces passivas por padrao (Loopback0 fica sem Hello)
 passive-interface default
 ! Reativa o envio de Hellos apenas na interface voltada para R02
 no passive-interface GigabitEthernet 1
 ! Retira o processo do estado shutdown padrao
 no shutdown
 end
wr
```

- Vamos validar se o EIGRPv6 foi aplicado na interface corretamente com o comando: **`show ipv6 eigrp interfaces`**

```ios
R01#show ipv6 eigrp interfaces
EIGRP-IPv6 Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      0        0/0       0/0           0       0/0            0           0
R01#
```

- Vamos verificar a topologia do EIGRPv6 com o comando: **`show ipv6 eigrp topology`**

```ios
R01#show ipv6 eigrp topology
EIGRP-IPv6 Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2001:DB8:0:1::/64, 1 successors, FD is 128256
        via Connected, Loopback0
P 2001:DB8:0:12::/64, 1 successors, FD is 2816
        via Connected, GigabitEthernet1

R01#
```

**Em R02:**

```ios
!
! CONFIGURACAO GERAL IPv6
!
ena
conf t
hostname R02
ipv6 unicast-routing
!
interface GigabitEthernet 1
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:0:12::2/64
 ipv6 eigrp 100
 no shutdown
 exit
!
interface GigabitEthernet 2
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:0:23::1/64
 ipv6 eigrp 100
 no shutdown
 exit
!
interface Loopback 0
 ipv6 address 2001:DB8:0:2::2/64
 ipv6 eigrp 100
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP IPv6 (CLASSIC MODE - AS 100)
!
ipv6 router eigrp 100
 ! Fixa o Router ID de 32 bits
 eigrp router-id 2.2.2.2
 ! Deixa todas as interfaces passivas por padrao (Loopback0 permanece sem Hello)
 passive-interface default
 ! Reativa o EIGRP/Hellos apenas nas duas interfaces fisicas que formam vizinhanca
 no passive-interface GigabitEthernet 1
 no passive-interface GigabitEthernet 2
 ! Retira o processo do estado shutdown padrao
 no shutdown
 end
wr
```

- Vamos validar se o EIGRPv6 foi aplicado nas interfaces corretamente com o comando: **`show ipv6 eigrp interfaces`**

```ios
R02#show ipv6 eigrp interfaces
EIGRP-IPv6 Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      1        0/0       0/0           2       0/0           50           0
Gi2                      0        0/0       0/0           0       0/0            0           0
R02#
```

- Vamos verificar a topologia do EIGRPv6 com o comando: **`show ipv6 eigrp topology`**

```ios
R02#show ipv6 eigrp topology
EIGRP-IPv6 Topology Table for AS(100)/ID(2.2.2.2)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2001:DB8:0:2::/64, 1 successors, FD is 128256
        via Connected, Loopback0
P 2001:DB8:0:1::/64, 1 successors, FD is 130816
        via FE80::1 (130816/128256), GigabitEthernet1
P 2001:DB8:0:12::/64, 1 successors, FD is 2816
        via Connected, GigabitEthernet1
P 2001:DB8:0:23::/64, 1 successors, FD is 2816
        via Connected, GigabitEthernet2

R02#
```

**Em R03:**

```ios
!
! CONFIGURACAO GERAL IPv6
!
ena
conf t
hostname R03
ipv6 unicast-routing
!
interface GigabitEthernet 2
 ipv6 address FE80::3 link-local
 ipv6 address 2001:DB8:0:23::2/64
 ipv6 eigrp 100
 no shutdown
 exit
!
interface Loopback 0
 ipv6 address 2001:DB8:0:3::3/64
 ipv6 eigrp 100
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP IPv6 (CLASSIC MODE - AS 100)
!
ipv6 router eigrp 100
 ! Fixa o Router ID de 32 bits
 eigrp router-id 3.3.3.3
 ! Coloca todas as interfaces em modo passivo por padrao (Loopback0 sem vizinhos)
 passive-interface default
 ! Reativa o envio de Hellos apenas na interface conectada a R02
 no passive-interface GigabitEthernet 2
 ! Retira o processo do estado shutdown padrao
 no shutdown
 end
wr
```

- Vamos validar se o EIGRPv6 foi aplicado na interface corretamente com o comando: **`show ipv6 eigrp interfaces`**

```ios
R03#show ipv6 eigrp interfaces
EIGRP-IPv6 Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi2                      1        0/0       0/0           4       0/0           50           0
R03#
```

- Vamos verificar a topologia do EIGRPv6 com o comando: **`show ipv6 eigrp topology`**

```ios
R03#show ipv6 eigrp topology
EIGRP-IPv6 Topology Table for AS(100)/ID(3.3.3.3)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2001:DB8:0:2::/64, 1 successors, FD is 130816
        via FE80::2 (130816/128256), GigabitEthernet2
P 2001:DB8:0:1::/64, 1 successors, FD is 131072
        via FE80::2 (131072/130816), GigabitEthernet2
P 2001:DB8:0:3::/64, 1 successors, FD is 128256
        via Connected, Loopback0
P 2001:DB8:0:12::/64, 1 successors, FD is 3072
        via FE80::2 (3072/2816), GigabitEthernet2
P 2001:DB8:0:23::/64, 1 successors, FD is 2816
        via Connected, GigabitEthernet2

R03#
```

**Validação das configurações (Classic Mode IPv6):**

- Em `R01`, `R02` e `R03`, rode `show ipv6 eigrp neighbors` e confirme a vizinhança ativa utilizando os endereços *Link-Local* (`FE80::`).

**R01:**

```ios
R01#show ipv6 eigrp neighbors
EIGRP-IPv6 Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   Link-local address:     Gi1                      13 00:02:26 1277  5000  0  7
    FE80::2
R01#
```

**R02:**

```ios
R02#show ipv6 eigrp neighbors
EIGRP-IPv6 Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   Link-local address:     Gi2                      14 00:01:30    2   100  0  3
    FE80::3
0   Link-local address:     Gi1                      14 00:02:48    1   100  0  4
    FE80::1
R02#
```

**R03:**

```ios
R03#show ipv6 eigrp neighbors
EIGRP-IPv6 Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   Link-local address:     Gi2                      13 00:02:14    4   100  0  6
    FE80::2
R03#
```

Com isso, conseguimos comprovar a vizinhança EIGRPv6 entre os 3 roteadores no *Classic Mode*.

- Rode `show ipv6 protocols` e verifique o `Router-ID`, o grupo multicast `FF02::A`, as interfaces ativas e os parâmetros **`k`** na configuração padrão.

**R01:**

```ios
R01#show ipv6 protocols
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "application"
IPv6 Routing Protocol is "ND"
IPv6 Routing Protocol is "eigrp 100"
EIGRP-IPv6 Protocol for AS(100)
  Metric weight K1=1, K2=0, K3=1, K4=0, K5=0
  Soft SIA disabled
  NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
  Router-ID: 1.1.1.1
  Topology : 0 (base)
    Active Timer: 3 min
    Distance: internal 90 external 170
    Maximum path: 16
    Maximum hopcount 100
    Maximum metric variance 1

  Interfaces:
    GigabitEthernet1
    Loopback0 (passive)
  Redistribution:
    None
R01#
```

**R02:**

```ios
R02#show ipv6 protocols
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "application"
IPv6 Routing Protocol is "ND"
IPv6 Routing Protocol is "eigrp 100"
EIGRP-IPv6 Protocol for AS(100)
  Metric weight K1=1, K2=0, K3=1, K4=0, K5=0
  Soft SIA disabled
  NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
  Router-ID: 2.2.2.2
  Topology : 0 (base)
    Active Timer: 3 min
    Distance: internal 90 external 170
    Maximum path: 16
    Maximum hopcount 100
    Maximum metric variance 1

  Interfaces:
    GigabitEthernet1
    GigabitEthernet2
    Loopback0 (passive)
  Redistribution:
    None
R02#
```

**R03:**

```ios
R03#show ipv6 protocols
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "application"
IPv6 Routing Protocol is "ND"
IPv6 Routing Protocol is "eigrp 100"
EIGRP-IPv6 Protocol for AS(100)
  Metric weight K1=1, K2=0, K3=1, K4=0, K5=0
  Soft SIA disabled
  NSF-aware route hold timer is 240
  EIGRP NSF disabled
     NSF signal timer is 20s
     NSF converge timer is 120s
  Router-ID: 3.3.3.3
  Topology : 0 (base)
    Active Timer: 3 min
    Distance: internal 90 external 170
    Maximum path: 16
    Maximum hopcount 100
    Maximum metric variance 1

  Interfaces:
    GigabitEthernet2
    Loopback0 (passive)
  Redistribution:
    None
R03#
```

Com isso, conseguimos revisar como ativar e configurar o **EIGRP for IPv6** no modo tradicional (*Classic Mode*).

---

## 🧪 Lab 03: Eigrp IPv6 - Ativação, Named Mode e Verificação Base

**Objetivo:** Revisar a ativação correta do EIGRP para IPv6 do zero no *Named Mode* (sintaxe hierárquica moderna com *address-family*, *af-interface* e *Wide Metrics* de 64 bits), configurar `ipv6 unicast-routing`, endereços *Link-Local* (`FE80::`), `router-id` de 32 bits, `passive-interface` e validar vizinhança, topologia e parâmetros operacionais antes de avançar para os cenários de troubleshooting.

### 1. Topologia Base IPv6 (Reaproveitada)

Conecte 3 roteadores em linha (utilizando as interfaces do CSR1000v):

- `R01 (Gi1)` $\leftrightarrow$ `R02 (Gi1)`: Rede `2001:DB8:0:12::/64` (`2001:DB8:0:12::1` e `2001:DB8:0:12::2`) + Link-Local `FE80::1` e `FE80::2`
- `R02 (Gi2)` $\leftrightarrow$ `R03 (Gi2)`: Rede `2001:DB8:0:23::/64` (`2001:DB8:0:23::1` e `2001:DB8:0:23::2`) + Link-Local `FE80::2` e `FE80::3`
- `R01 (Loopback0)`: `2001:DB8:0:1::1/64` (Simulando uma LAN interna sem vizinhos EIGRP)
- `R02 (Loopback0)`: `2001:DB8:0:2::2/64` (Simulando uma LAN interna sem vizinhos EIGRP)
- `R03 (Loopback0)`: `2001:DB8:0:3::3/64` (Simulando uma LAN interna sem vizinhos EIGRP)

![TOPOLOGIA](./Imagens/02.png)

### 2. Bloco A: Ativação no Named Mode IPv6 (R01, R02 e R03)

No *Named Mode* para IPv6, toda a configuração fica centralizada sob a instância nomeada (`router eigrp <NOME>`), utilizando `address-family ipv6 unicast autonomous-system <AS>`, `af-interface` (para ajustes específicos de interface, como `passive-interface` / `no passive-interface`) e habilitando o IPv6 nas interfaces. Assim como no modo clássico, **não existe comando `network`** para IPv6, e o *Named Mode* ativa automaticamente as **Wide Metrics (64 bits)**.

Para manter a borda e interfaces internas protegidas contra adjacências indesejadas, aplicamos `passive-interface` dentro de `af-interface default` e reativamos apenas os enlaces físicos (`no passive-interface`) que realmente precisam trocar pacotes *Hello* em `FF02::A` e formar vizinhança via *Link-Local* (`FE80::/10`).

**Em R01:**

```ios
!
! CONFIGURACAO GERAL IPv6
!
ena
conf t
hostname R01
ipv6 unicast-routing
!
interface GigabitEthernet 1
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:0:12::1/64
 ipv6 enable
 no shutdown
 exit
!
interface Loopback 0
 ipv6 address 2001:DB8:0:1::1/64
 ipv6 enable
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP IPv6 (NAMED MODE - AS 100)
!
router eigrp ENCOR_LAB
 address-family ipv6 unicast autonomous-system 100
  eigrp router-id 1.1.1.1
  af-interface default
   passive-interface
   exit-af-interface
  af-interface GigabitEthernet 1
   no passive-interface
   exit-af-interface
  exit-address-family
 end
wr
```

- Vamos validar se o EIGRPv6 foi aplicado na interface corretamente com o comando: **`show eigrp address-family ipv6 interfaces`**

```ios
R01#show eigrp address-family ipv6 interfaces
EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      1        0/0       0/0           2       0/0            0           0
R01#
```

- Vamos verificar a topologia do EIGRPv6 com o comando: **`show eigrp address-family ipv6 topology`**

```ios
R01#show eigrp address-family ipv6 topology
EIGRP-IPv6 VR(ENCOR_LAB) Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2001:DB8:0:12::/64, 1 successors, FD is 1310720
        via Connected, GigabitEthernet1
P 2001:DB8:0:1::/64, 1 successors, FD is 163840
        via Connected, Loopback0
P 2001:DB8:0:23::/64, 1 successors, FD is 1392640
        via FE80::2 (1392640/1310720), GigabitEthernet1
P 2001:DB8:0:3::/64, 1 successors, FD is 1474560
        via FE80::2 (1474560/163840), GigabitEthernet1

R01#
```

**Em R02:**

```ios
!
! CONFIGURACAO GERAL IPv6
!
ena
conf t
hostname R02
ipv6 unicast-routing
!
interface GigabitEthernet 1
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:0:12::2/64
 ipv6 enable
 no shutdown
 exit
!
interface GigabitEthernet 2
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:0:23::1/64
 ipv6 enable
 no shutdown
 exit
!
interface Loopback 0
 ipv6 address 2001:DB8:0:2::2/64
 ipv6 enable
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP IPv6 (NAMED MODE - AS 100)
!
router eigrp ENCOR_LAB
 address-family ipv6 unicast autonomous-system 100
  eigrp router-id 2.2.2.2
  af-interface default
   passive-interface
   exit-af-interface
  af-interface GigabitEthernet 1
   no passive-interface
   exit-af-interface
  af-interface GigabitEthernet 2
   no passive-interface
   exit-af-interface
  exit-address-family
 end
wr
```

- Vamos validar se o EIGRPv6 foi aplicado nas interfaces corretamente com o comando: **`show eigrp address-family ipv6 interfaces`**

```ios
R02#show eigrp address-family ipv6 interfaces
EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      1        0/0       0/0           2       0/0           50           0
Gi2                      1        0/0       0/0           2       0/0           50           0
R02#
```

- Vamos verificar a topologia do EIGRPv6 com o comando: **`show eigrp address-family ipv6 topology`**

```ios
R02#show eigrp address-family ipv6 topology
EIGRP-IPv6 VR(ENCOR_LAB) Topology Table for AS(100)/ID(2.2.2.2)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2001:DB8:0:12::/64, 1 successors, FD is 1310720
        via Connected, GigabitEthernet1
P 2001:DB8:0:23::/64, 1 successors, FD is 1310720
        via Connected, GigabitEthernet2
P 2001:DB8:0:1::/64, 1 successors, FD is 1392640
        via FE80::1 (1392640/163840), GigabitEthernet1
P 2001:DB8:0:3::/64, 1 successors, FD is 1392640
        via FE80::3 (1392640/163840), GigabitEthernet2

R02#
```

**Em R03:**

```ios
!
! CONFIGURACAO GERAL IPv6
!
ena
conf t
hostname R03
ipv6 unicast-routing
!
interface GigabitEthernet 2
 ipv6 address FE80::3 link-local
 ipv6 address 2001:DB8:0:23::2/64
 ipv6 enable
 no shutdown
 exit
!
interface Loopback 0
 ipv6 address 2001:DB8:0:3::3/64
 ipv6 enable
 no shutdown
 exit
!
! CONFIGURACAO DO EIGRP IPv6 (NAMED MODE - AS 100)
!
router eigrp ENCOR_LAB
 address-family ipv6 unicast autonomous-system 100
  eigrp router-id 3.3.3.3
  af-interface default
   passive-interface
   exit-af-interface
  af-interface GigabitEthernet 2
   no passive-interface
   exit-af-interface
  exit-address-family
 end
wr
```

- Vamos validar se o EIGRPv6 foi aplicado na interface corretamente com o comando: **`show eigrp address-family ipv6 interfaces`**

```ios
R03#show eigrp address-family ipv6 interfaces
EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi2                      1        0/0       0/0           2       0/0           50           0
R03#
```

- Vamos verificar a topologia do EIGRPv6 com o comando: **`show eigrp address-family ipv6 topology`**

```ios
R03#show eigrp address-family ipv6 topology
EIGRP-IPv6 VR(ENCOR_LAB) Topology Table for AS(100)/ID(3.3.3.3)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2001:DB8:0:12::/64, 1 successors, FD is 1966080
        via FE80::2 (1966080/1310720), GigabitEthernet2
P 2001:DB8:0:23::/64, 1 successors, FD is 1310720
        via Connected, GigabitEthernet2
P 2001:DB8:0:3::/64, 1 successors, FD is 163840
        via Connected, Loopback0
P 2001:DB8:0:1::/64, 1 successors, FD is 2048000
        via FE80::2 (2048000/1392640), GigabitEthernet2

R03#
```

**Validação das configurações (Named Mode IPv6):**

- Em `R01`, `R02` e `R03`, rode `show eigrp address-family ipv6 neighbors` e confirme a vizinhança ativa via *Link-Local* (`FE80::`).

**R01:**

```ios
R01#show eigrp address-family ipv6 neighbors
EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   Link-res: FE80::2       Gi1                      14 00:06:17    2   100  0  6
R01#
```

**R02:**

```ios
R02#show eigrp address-family ipv6 neighbors
EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   Link-res: FE80::3       Gi2                      13 00:02:21    2   100  0  3
0   Link-res: FE80::1       Gi1                      14 00:06:50    2   100  0  4
R02#
```

**R03:**

```ios
R03#show eigrp address-family ipv6 neighbors
EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   Link-res: FE80::2       Gi2                      12 00:03:00    2   100  0  7
R03#
```

Com isso, conseguimos comprovar a vizinhança EIGRPv6 entre os 3 roteadores no *Named Mode*.

- Rode `show ipv6 protocols` e verifique o `Router-ID`, o grupo multicast `FF02::A`, as interfaces ativas e os parâmetros **`k`** / **Wide Metrics (64-bit)** na configuração padrão.

**R01:**

```ios
R01#show ipv6 protocols
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "application"
IPv6 Routing Protocol is "eigrp ENCOR_LAB"
  EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0 K6=0
    Metric rib-scale 128
    Metric version 64bit
    Soft SIA disabled
    NSF-aware route hold timer is 240
    Router-ID: 1.1.1.1
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1
      Total Prefix Count: 4
      Total Redist Count: 0
  Interfaces:
    GigabitEthernet1
    Loopback0 (passive)
  Redistribution:
    None
R01#
```

**R02:**

```ios
R02#show ipv6 protocols
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "application"
IPv6 Routing Protocol is "eigrp ENCOR_LAB"
  EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0 K6=0
    Metric rib-scale 128
    Metric version 64bit
    Soft SIA disabled
    NSF-aware route hold timer is 240
    Router-ID: 2.2.2.2
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1
      Total Prefix Count: 4
      Total Redist Count: 0
  Interfaces:
    GigabitEthernet1
    GigabitEthernet2
    Loopback0 (passive)
  Redistribution:
    None
R02#
```

**R03:**

```ios
R03#show ipv6 protocols
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "application"
IPv6 Routing Protocol is "eigrp ENCOR_LAB"
  EIGRP-IPv6 VR(ENCOR_LAB) Address-Family Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0 K6=0
    Metric rib-scale 128
    Metric version 64bit
    Soft SIA disabled
    NSF-aware route hold timer is 240
    Router-ID: 3.3.3.3
    Topology : 0 (base)
      Active Timer: 3 min
      Distance: internal 90 external 170
      Maximum path: 4
      Maximum hopcount 100
      Maximum metric variance 1
      Total Prefix Count: 4
      Total Redist Count: 0
  Interfaces:
    GigabitEthernet2
    Loopback0 (passive)
  Redistribution:
    None
R03#
```

Com isso, conseguimos revisar como ativar e configurar o **EIGRP for IPv6** no **Named Mode** com `address-family ipv6 unicast`, `af-interface`, *Wide Metrics* de 64 bits e controle de interfaces passivas (`passive-interface` / `no passive-interface`), mantendo a validação completa de vizinhança, topologia e parâmetros do protocolo.

## Revisão Rápida de Comandos EIGRP (IPv4 e IPv6)

| Modo             | Comando                                                                       | Família     | Explicação                                                                                                                                          |
| :---             | :---                                                                          | :---        | :---                                                                                                                                                |
| **Classic Mode** | `router eigrp <AS>`                                                           | IPv4        | Inicia o processo EIGRP clássico sob o número de *Autonomous System* especificado.                                                                  |
| **Classic Mode** | `network <rede> <wildcard>`                                                   | IPv4        | Habilita o EIGRP nas interfaces cujo IP casa com a sub-rede e *wildcard mask* (`255.255.255.255 - máscara`).                                        |
| **Classic Mode** | `ipv6 router eigrp <AS>`                                                      | IPv6        | Cria o processo EIGRP clássico para IPv6; nasce em `shutdown` e exige `no shutdown` para operar.                                                    |
| **Classic Mode** | `ipv6 eigrp <AS>`                                                             | IPv6        | Ativa o EIGRP diretamente na interface (substitui o comando `network` do IPv4); exige `ipv6 unicast-routing` global.                                |
| **Named Mode**   | `router eigrp <NOME>`                                                         | IPv4 / IPv6 | Cria a instância hierárquica unificada e habilita *Wide Metrics* (64 bits) por padrão.                                                              |
| **Named Mode**   | `address-family ipv4 unicast autonomous-system <AS>`                          | IPv4        | Entra no contexto IPv4 do *Named Mode*, onde se usa `network <rede> <wildcard>` e `eigrp router-id`.                                                |
| **Named Mode**   | `address-family ipv6 unicast autonomous-system <AS>`                          | IPv6        | Entra no contexto IPv6 do *Named Mode* (sem comando `network`); interfaces com IPv6 ativo entram conforme configuração de interface/`af-interface`. |
| **Ambos**        | `passive-interface default` / `no passive-interface <if>` (ou `af-interface`) | IPv4 / IPv6 | Bloqueia *Hellos* por padrão em todas as interfaces (evitando vizinhos indesejados) e reativa apenas os enlaces desejados.                          |
| **Validação**    | `show ip eigrp neighbors` / `show ipv6 eigrp neighbors`                       | IPv4 / IPv6 | Lista vizinhos EIGRP ativos (em IPv6, o vizinho é identificado pelo endereço *Link-Local* `FE80::`).                                                |
| **Validação**    | `show ip protocols` / `show ipv6 protocols`                                   | IPv4 / IPv6 | Exibe *Router-ID*, pesos `K1–K5`, versão de métrica (32 ou 64 bits), interfaces ativas/passivas e prefixos/fontes.                                  |