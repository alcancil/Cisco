# EIGRP Named Mode — Fechamento ENCOR 350-401 (3.2.a): Autenticação, UCMP Assimétrico e Troubleshooting

- [EIGRP Named Mode — Fechamento ENCOR 350-401 (3.2.a): Autenticação, UCMP Assimétrico e Troubleshooting](#eigrp-named-mode--fechamento-encor-350-401-32a-autenticação-ucmp-assimétrico-e-troubleshooting)
  - [🎯 Objetivo e Escopo Operacional](#-objetivo-e-escopo-operacional)
  - [Topologia da Bancada no EVE-NG (`R01`–`R04`)](#topologia-da-bancada-no-eve-ng-r01r04)
    - [Tabela de Cabeamento e Endereçamento IP](#tabela-de-cabeamento-e-endereçamento-ip)
  - [1. Autenticação em EIGRP Named Mode (`af-interface`)](#1-autenticação-em-eigrp-named-mode-af-interface)
  - [2. Roteiro Reprodutível de UCMP Assimétrico (`1 Successor` + `1 Feasible Successor`)](#2-roteiro-reprodutível-de-ucmp-assimétrico-1-successor--1-feasible-successor)
    - [Ajuste de assimetria moderada em `Gi2` para forçar UCMP (`1 Successor` + `1 Feasible Successor`)](#ajuste-de-assimetria-moderada-em-gi2-para-forçar-ucmp-1-successor--1-feasible-successor)
      - [Evidência de UCMP assimétrico validada em `R01` (`delay 2` em `Gi2`)](#evidência-de-ucmp-assimétrico-validada-em-r01-delay-2-em-gi2)
  - [3. Troubleshooting de Adjacência, Convergência e SIA](#3-troubleshooting-de-adjacência-convergência-e-sia)
    - [Fluxograma de Diagnóstico Operacional (EIGRP Named Mode)](#fluxograma-de-diagnóstico-operacional-eigrp-named-mode)
    - [Matriz de Diagnóstico e Resolução de Problemas](#matriz-de-diagnóstico-e-resolução-de-problemas)
    - [⚠️ Alerta Técnico — Troubleshooting de Campo](#️-alerta-técnico--troubleshooting-de-campo)
  - [4. Análise de Pacotes no Wireshark (Validação do Laboratório)](#4-análise-de-pacotes-no-wireshark-validação-do-laboratório)
    - [Filtros e Comandos Rápidos do Wireshark](#filtros-e-comandos-rápidos-do-wireshark)
  - [5. Checklist de Encerramento do Módulo EIGRP](#5-checklist-de-encerramento-do-módulo-eigrp)

## 🎯 Objetivo e Escopo Operacional

Este módulo fecha as lacunas de **autenticação por interface (`af-interface`)**, **validação reprodutível de UCMP assimétrico** e **troubleshooting operacional** do **EIGRP Named Mode** (processo `ENCOR_LAB`, `autonomous-system 100`) para o tópico **3.2.a** do **CCNP ENCOR 350-401**. Para manter continuidade e agilidade na bancada, reaproveitamos exatamente a mesma topologia anterior no EVE-NG (`R01`–`R04`, enlaces ponto a ponto e prefixos de destino), partindo de um *baseline* limpo antes de aplicar os novos testes.

## Topologia da Bancada no EVE-NG (`R01`–`R04`)

A topologia conta com quatro roteadores interligados por enlaces ponto a ponto redundantes que permitem caminhos de custo igual e desigual entre `R01` (ponto de origem e análise de balanceamento/filtragem) e os prefixos de destino hospedados em `R04` (`10.44.1.0/24`, `10.44.2.0/24` e `10.44.3.0/24`).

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

## 1. Autenticação em EIGRP Named Mode (`af-interface`)

No *Named Mode*, a autenticação é configurada dentro de `af-interface` (não na interface física), utilizando *key-chain* e algoritmos como `md5` ou `hmac-sha-256` (conforme suporte da imagem IOS-XE).

```iosxe
! --- Key-chain de exemplo (ajuste a chave em producao) ---
key chain KC_EIGRP_100
 key 1
  key-string ChaveLabEIGRP100
  cryptographic-algorithm hmac-sha-256
  end
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface GigabitEthernet1
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
 exit-address-family
end
```

Logo que entramos com o comando authentication mode hmac-sha-256 7 LINE, recebemos um log no console indicando que a autenticação com o algorítmo HMAC-SHA-256 foi habilitada e ele derruba a interface no EIGRP até completarmos o processo nos roteadores vizinhos.

**`*Dec 20 20:31:10.525: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is down: authentication HMAC-SHA-256 configured`**

Agora devemos configurar todos os roteadores ajustando as interfaces.

<details>
<summary>Ver resposta / valores coletados para 10.44.1.0/24</summary>

**R01**  

```iosxe
ena
conf t
! --- Key-chain de exemplo (ajuste a chave em producao) ---
key chain KC_EIGRP_100
 key 1
  key-string ChaveLabEIGRP100
  cryptographic-algorithm hmac-sha-256
  end
!
ena
conf t
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface GigabitEthernet1
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
  af-interface GigabitEthernet2
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
 exit-address-family
end
wr
```

**R02**  

```iosxe
ena
conf t
! --- Key-chain de exemplo (ajuste a chave em producao) ---
key chain KC_EIGRP_100
 key 1
  key-string ChaveLabEIGRP100
  cryptographic-algorithm hmac-sha-256
  end
!
ena
conf t
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface GigabitEthernet1
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
  af-interface GigabitEthernet2
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
 exit-address-family
end
wr
```

**R03**  

```iosxe
ena
conf t
! --- Key-chain de exemplo (ajuste a chave em producao) ---
key chain KC_EIGRP_100
 key 1
  key-string ChaveLabEIGRP100
  cryptographic-algorithm hmac-sha-256
  end
!
ena
conf t
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface GigabitEthernet1
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
  af-interface GigabitEthernet2
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
 exit-address-family
end
wr
```

**R04**  

```iosxe
ena
conf t
! --- Key-chain de exemplo (ajuste a chave em producao) ---
key chain KC_EIGRP_100
 key 1
  key-string ChaveLabEIGRP100
  cryptographic-algorithm hmac-sha-256
  end
!
ena
conf t
!
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  af-interface GigabitEthernet1
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
  af-interface GigabitEthernet2
   authentication mode hmac-sha-256 7 LINE
   authentication key-chain KC_EIGRP_100
  exit-af-interface
 exit-address-family
end
wr
```

</details>
  
Comandos de verificação:

- **`show key chain`** : mostra a chave de autenticação configurada
- **`show eigrp address-family ipv4 interfaces detail`** : mostra os detalhes do eigrp nas interfaces para o ipv4
- **`show eigrp address-family ipv4 neighbors`**

```iosxe
R01#show key chain KC_EIGRP_100
Key-chain KC_EIGRP_100:
    key 1 -- text "ChaveLabEIGRP100"
        accept lifetime (always valid) - (always valid) [valid now]
        send lifetime (always valid) - (always valid) [valid now]
R01#show eigrp address-family ipv4 interfaces detail
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      1        0/0       0/0           1       0/0           50           0
  Hello-interval is 5, Hold-time is 15
  Split-horizon is enabled
  Next xmit serial <none>
  Packetized sent/expedited: 5/2
  Hello's sent/expedited: 158/3
  Un/reliable mcasts: 0/5  Un/reliable ucasts: 8/4
  Mcast exceptions: 0  CR packets: 0  ACKs suppressed: 0
  Retransmissions sent: 2  Out-of-sequence rcvd: 0
  Topology-ids on interface - 0
  Authentication mode is HMAC-SHA-256, key-chain is "KC_EIGRP_100"
  Topologies advertised on this interface:  base
  Topologies not advertised on this interface:

Gi2                      1        0/0       0/0           1       0/0           50           0
  Hello-interval is 5, Hold-time is 15
  Split-horizon is enabled
  Next xmit serial <none>
  Packetized sent/expedited: 5/0
  Hello's sent/expedited: 156/3
  Un/reliable mcasts: 0/5  Un/reliable ucasts: 7/4
  Mcast exceptions: 0  CR packets: 0  ACKs suppressed: 0
  Retransmissions sent: 2  Out-of-sequence rcvd: 0
  Topology-ids on interface - 0
  Authentication mode is HMAC-SHA-256, key-chain is "KC_EIGRP_100"
  Topologies advertised on this interface:  base
  Topologies not advertised on this interface:

R01#show eigrp address-family ipv4 neighbors
EIGRP-IPv4 VR(ENCOR_LAB) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   10.13.0.2               Gi2                      10 00:06:15    1   100  0  17
0   10.12.0.2               Gi1                      13 00:06:26    1   100  0  16
R01#
```

![AUTH_AF_INTERFACE](./Imagens/02.png)

---CONTINUAR DAQUI---

## 2. Roteiro Reprodutível de UCMP Assimétrico (`1 Successor` + `1 Feasible Successor`)

Para evitar o empate inicial em ECMP (`2 Successors` com mesma métrica) e o estouro do teto de `variance` visto em testes anteriores com `delay 100` + `offset-list`:

1. Remova filtros (`no distribute-list ...`) e incrementos residuais (`no offset-list ...`, `no delay`) no enlace alternativo (`Gi2` em `R01`).

```iosxe
R01(config)#router eigrp ENCOR_LAB
R01(config-router)#address-family ipv4 autonomous-system 100
R01(config-router-af)#topology base
R01(config-router-af-topology)#no distribute-list prefix PL_FILTRO_10_44 in Gi$
R01(config-router-af-topology)#end
*Dec 20 22:43:09.745: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.13.0.2 (GigabitEthernet2) is resync: intf route configuration changed
R01#
```

2. Introduza uma assimetria moderada apenas no enlace secundário até obter **1 Successor** via `R02` (`Gi1`) e **1 Feasible Successor** via `R03` (`Gi2`) que cumpra $\text{RD}_{\text{R03}} < \text{FD}_{\text{R02}}$.  
  
3. Configure `variance` acima da razão inteira entre as métricas e valide na RIB:  

```iosxe
ena
conf t
router eigrp ENCOR_LAB
 address-family ipv4 unicast autonomous-system 100
  topology base
   variance 3
   traffic-share balanced
   maximum-paths 4
  exit-af-topology
 exit-address-family
end
```

Critérios de aceite na coleta:

- `show eigrp address-family ipv4 topology 10.44.1.0 255.255.255.0`: `1 Successor(s)` e descritor de `10.13.0.2` presente com $\text{RD} < \text{FD}$.
- `show ip route 10.44.1.0`: dois *next-hops* com `traffic share count` assimétrico (diferente de `1/1` em ambos).

![UCMP_ASSIMETRICO_RIB](./Imagens/03.png)

**R01**  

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
  Last update from 10.13.0.2 on GigabitEthernet2, 00:09:38 ago
  Routing Descriptor Blocks:
    10.13.0.2, from 10.13.0.2, 00:09:38 ago, via GigabitEthernet2
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
  * 10.12.0.2, from 10.12.0.2, 00:09:38 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 1
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
R01#
```

Nesta coleta em `R01`, a bancada ainda não atendeu aos critérios de aceite de **UCMP assimétrico**: a *Topology Table* mostra `2 Successor(s)` (`FD is 2048000`, `RIB is 16000`) com métricas idênticas `(2048000/1392640)` em `10.12.0.2` (`GigabitEthernet1`) e `10.13.0.2` (`GigabitEthernet2`), e a *RIB* mantém `traffic share count is 1` em ambos os *next-hops* (**ECMP**). Para comprovar a assimetria exigida, ainda falta aplicar um ajuste moderado apenas no enlace secundário (`Gi2`) que diferencie os custos sem ultrapassar o teto de `variance`.

### Ajuste de assimetria moderada em `Gi2` para forçar UCMP (`1 Successor` + `1 Feasible Successor`)

Como os dois caminhos empataram em `(2048000/1392640)`, aplicamos um incremento moderado de **delay** apenas na interface `GigabitEthernet2` de `R01` (sem `offset-list` residual) para que:

- O caminho via `R02` (`10.12.0.2` / `Gi1`) fique como único **Successor** (`FD = 2048000`, `RIB = 16000`).
- O caminho via `R03` (`10.13.0.2` / `Gi2`) permaneça elegível como **Feasible Successor** ($\text{RD}_{\text{R03}} < \text{FD}_{\text{R02}}$) e dentro do teto de `variance 3` ($\text{Métrica}_{\text{R03}} < 2048000 \times 3$).

```iosxe
R01#conf t
R01(config)#interface GigabitEthernet2
R01(config-if)#delay 2
R01(config-if)#end
```

Após o resync do DUAL, confira os critérios de aceite na Topology Table e na RIB:

```iosxe
R01#show eigrp address-family ipv4 topology 10.44.1.0 255.255.255.0
R01#show ip route 10.44.1.0
```

- **Topology Table**: confirme **1 Successor(s) (10.12.0.2)** e o descritor de **10.13.0.2** com métrica composta superior a **2048000**, porém menor que **6144000** e com RD<FDRD<FD.
  
- **RIB:* confirme os dois next-hops ativos com **traffic share count** assimétrico (ex.: **2** no caminho principal e **1** no secundário; se **delay 2** ainda não quebrar o empate ou ultrapassar **variance 3**, ajuste o valor em passos pequenos de **1 a 5** ou teste **offset-list** menor).

#### Evidência de UCMP assimétrico validada em `R01` (`delay 2` em `Gi2`)

Com `delay 2` em `GigabitEthernet2` e `variance 3` em `topology base`, a assimetria ficou comprovada na **RIB** (`traffic share count` de `120` via `Gi1` e `91` via `Gi2`, proporcionalmente inverso às métricas `16000` e `21120`):

- **Topology Table:** `10.12.0.2` (`2048000/1392640`) e `10.13.0.2` (`2703360/1392640`), atendendo $\text{RD} < \text{FD}$ e $\text{Métrica} < \text{FD} \times 3$ (`6144000`). Nota: o IOS-XE exibiu `2 Successor(s)` no cabeçalho mesmo com métricas distintas, mas a RIB confirma o balanceamento desigual.
- **RIB:** dois *next-hops* ativos com `traffic share count` assimétrico (`120` vs. `91`), validando o critério de aceite de UCMP.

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
      Composite metric is (2703360/1392640), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 31250000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 2
        Originating router is 4.4.4.4

R01#show ip route 10.44.1.0
Routing entry for 10.44.1.0/24
  Known via "eigrp 100", distance 90, metric 16000, type internal
  Redistributing via eigrp 100
  Last update from 10.13.0.2 on GigabitEthernet2, 00:00:28 ago
  Routing Descriptor Blocks:
    10.13.0.2, from 10.13.0.2, 00:00:28 ago, via GigabitEthernet2
      Route metric is 21120, traffic share count is 91
      Total delay is 31 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
  * 10.12.0.2, from 10.12.0.2, 00:00:28 ago, via GigabitEthernet1
      Route metric is 16000, traffic share count is 120
      Total delay is 21 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 2
```

## 3. Troubleshooting de Adjacência, Convergência e SIA

### Fluxograma de Diagnóstico Operacional (EIGRP Named Mode)

```mermaid
flowchart TD
    A["🚨 Vizinho EIGRP não sobe / caiu"] --> B{"Camada 1/2 e IP OK?\n(Ping / Link Up)"}
    
    B -- Não --> C["🔍 Verificar:\n• Link físico/vlan\n• Sub-rede e IP/máscara\n• ACLs (Protocolo 88 e Multicast 224.0.0.10)"]
    
    B -- Sim --> D{"AS, K-values e\nAutenticação Iguais?"}
    
    D -- Não --> E["🔧 Alinhar:\n• Autonomous-System idêntico\n• Metric Weights (K1-K5)\n• Key-ID, Algoritmo e String (af-interface)"]
    
    D -- Sim --> F{"Interface em Passive\nou Filtro Ativo?"}
    
    F -- Sim --> G["🛠️ Corrigir:\n• no passive-interface\n• Verificar distribute-list / prefix-list\n• Checar MTU e temporizadores"]
    
    F -- Não --> H["✅ Adjacência Ativa:\nshow eigrp address-family ipv4 neighbors"]
    
    style A fill:#D9381E,stroke:#333,stroke-width:2px,color:#FFF
    style B fill:#1B365D,stroke:#00B4D8,stroke-width:2px,color:#FFF
    style D fill:#1B365D,stroke:#00B4D8,stroke-width:2px,color:#FFF
    style F fill:#1B365D,stroke:#00B4D8,stroke-width:2px,color:#FFF
    style C fill:#FFEBEB,stroke:#D9381E,stroke-width:1px,color:#222
    style E fill:#FFEBEB,stroke:#D9381E,stroke-width:1px,color:#222
    style G fill:#FFEBEB,stroke:#D9381E,stroke-width:1px,color:#222
    style H fill:#E2F9E1,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

---

### Matriz de Diagnóstico e Resolução de Problemas

| **Sintoma Operacional**                        | **Causa Provável**                                                                                                                                                                                                                       |** Comandos de Investigação & Resolução**                                                                                                            |
| :---                                           | :---                                                                                                                                                                                                                                     | :---                                                                                                                                                |
| **Adjacência não forma ou cai continuamente**  | • Divergência de Autonomous System (`AS 100`) <br>• Pesos de métrica (`K-values`) incompatíveis <br>• Incompatibilidade na `key chain` ou algoritmo (`af-interface`) <br>• Interface configurada acidentalmente como `passive-interface` | `show eigrp address-family ipv4 interfaces detail` <br>`show eigrp address-family ipv4 neighbors` <br>`debug eigrp packets hello`                   |
| **Rota sumiu da Topology Table**               | • Filtro restritivo em `distribute-list` na `topology base` <br>• `offset-list` aplicando métrica infinita (`2147483647`) <br>• Interface de destino em shutdown ou sem rede associada                                                   | `show eigrp address-family ipv4 topology all-links` <br>`show run \| section router eigrp` <br>`show ip protocols`                                  |
| **Stuck-in-Active (SIA) / Lentidão**           | • Domínio de consulta (*Query*) amplo sem sumarização <br>• Falta de configuração de `stub` nos roteadores de borda <br>• Enlace congestionado ou com alta perda de pacotes impedindo respostas                                          | `show eigrp address-family ipv4 topology active` <br>`show eigrp address-family ipv4 neighbors detail` <br>`show eigrp address-family ipv4 traffic` |
| **RIB com apenas 1 rota apesar de `variance`** | • O caminho alternativo falhou na *Feasibility Condition* ($\text{RD} \ge \text{FD}$) <br>• Métrica do Feasible Successor excedeu o teto ($\text{Métrica} \ge \text{FD} \times \text{variance}$) <br>• `maximum-paths` limitado a 1      | `show eigrp address-family ipv4 topology <prefixo>` <br>`show ip route <prefixo>` <br>`show eigrp address-family ipv4 topology`                     |
| **Adjacência não forma**                       | Divergência de `AS`, `K-values` ou `af-interface` auth                                                                                                                                                                                   | `show eigrp address-family ipv4 interfaces detail`                                                                                                  |
| **Rota some da `Topology`**                    | `distribute-list` com `deny` implícito/explícito ou `offset-list` infinito                                                                                                                                                               | `show eigrp address-family ipv4 topology all-links`                                                                                                 |
| ***Stuck-in-Active* (SIA)**                    | Domínio de consulta grande sem sumarização ou `stub`                                                                                                                                                                                     | `show eigrp address-family ipv4 topology active`                                                                                                    |
| **RIB com 1 rota apesar de `variance`**        | Falha em $\text{RD} < \text{FD}$ ou $\text{Métrica} \ge \text{FD} \times \text{variance}$                                                                                                                                                | `show ip route <prefixo>`                                                                                                                           |

---

### ⚠️ Alerta Técnico — Troubleshooting de Campo

> 🛑 **ALERTA TÉCNICO:** Se a adjacência cair intermitentemente ou travar em `SIA (Stuck-in-Active)`, certifique-se de que pacotes multicast EIGRP (IP protocol 88 / 224.0.0.10) não estão sendo dropados por ACLs de controle de plano ou segurança de porta na infraestrutura subjacente.

## 4. Análise de Pacotes no Wireshark (Validação do Laboratório)

Capture o tráfego diretamente nos enlaces `R01 Gi1 ↔ R02 Gi1` e `R01 Gi2 ↔ R03 Gi2` no EVE-NG (IP protocol `88`, multicast `224.0.0.10`) e salve as evidências na pasta `./Imagens/` ao lado deste `README.md`:

1. Captura de **Hello** ou **Update** em `Gi1` com o bloco de autenticação expandido.

Filtro: `eigrp && (eigrp.opcode == 5 || eigrp.opcode == 1) && eigrp.auth`

![WIRESHARK](./Imagens/04.png)

### Filtros e Comandos Rápidos do Wireshark

| Filtro / Comando Wireshark                            | O que faz / Explicação                                          | O que analisar na captura                                                                 |
| :---                                                  | :---                                                            | :---                                                                                      |
| `eigrp`                                               | Filtra todo o tráfego EIGRP no enlace capturado.                | Presença contínua de *Hellos* e *ACKs* sem quedas ou retransmissões excessivas.           |
| `eigrp && (eigrp.opcode == 5 \|\| eigrp.opcode == 1)` | Isola pacotes com campos ou TLVs de autenticação EIGRP.         | Algoritmo (`HMAC-SHA-256` / `MD5`), `Key ID` (`1`) e *digest* presente em ambos os lados. |
| `eigrp.opcode == 5`                                   | Filtra pacotes **Hello** (descoberta e *keepalive*).            | Intervalos regulares e ausência de bloqueio por falha de autenticação/parâmetros.         |
| `eigrp.opcode == 1`                                   | Filtra pacotes **Update** (anúncio de rotas e métricas).        | *Bandwidth*, *Delay* escalado e coerência com o `Composite metric` da *Topology Table*.   |
| `eigrp.opcode == 3`                                   | Filtra pacotes **Query** (consulta DUAL por rota alternativa).  | Alcance da consulta e se há contenção por sumarização ou `stub`.                          |
| `eigrp.opcode == 4`                                   | Filtra pacotes **Reply** (resposta à consulta DUAL).            | Tempo de resposta e confirmação de retorno ao estado `Passive`.                           |
| `eigrp.opcode == 10 \|\| eigrp.opcode == 11`          | Filtra **SIA-Query** e **SIA-Reply** (convergência prolongada). | Vizinho que não respondeu no prazo e possível *Stuck-in-Active* no domínio.               |

## 5. Checklist de Encerramento do Módulo EIGRP

- [ ] Autenticação em `af-interface` (HMAC-SHA-256) testada e adjacência estável.
- [ ] Evidências do Wireshark salvas em `./Imagens/`:
  - `01_wireshark_auth_hmac.png` — Pacote **Hello** ou **Update** (`eigrp && eigrp.opcode in {5 1}`) com o bloco `Authentication SHA256` (`Key ID: 1` e `Digest`) expandido.
  - `02_wireshark_ucmp_dados.png` — Tráfego de dados encaminhado pelo UCMP entre `Gi1` e `Gi2` (ou `02_wireshark_ucmp_update.png` com comparação de **Updates** para `10.44.1.0/24`).
  - `03_wireshark_query_sia.png` — Pacotes **Query / Reply** ou **SIA-Query / SIA-Reply** (`eigrp.opcode in {3 4 10 11}`) durante falha/bloqueio de enlace.
- [ ] Captura CLI de UCMP assimétrico (`traffic share count` desigual) anexada ao laboratório anterior.
- [ ] Módulo IPv6 (`12 - EIGRP_Named_Mode_IPv6/README.md`) revisado e validado.