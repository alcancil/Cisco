# 13 — EIGRP Named Mode Dual-Stack (Parte 2: Engenharia de Caminhos, ECMP/UCMP, Filtragem e Query/SIA)

> **Escopo do Módulo (CCNP 350-401 ENCOR)**
> Esta é a **Parte 2 de 2** do laboratório de EIGRP em pilha dupla (Dual-Stack IPv4/IPv6) utilizando **EIGRP Named Mode**. Partindo do *baseline* validado na **Parte 1 (12)**, vamos aplicar **engenharia de caminhos** para desviar o tráfego para uma rota alternativa, explorar **ECMP vs. UCMP (`variance`)**, realizar **filtragem de rotas (`distribute-list` / `prefix-list`)** e provocar/analisar **Query e SIA (Stuck in Active)** com capturas no **Wireshark** durante todo o fluxo.

---

## 1. Mesma Topologia Base (7 Roteadores + 2 VPCS)

A **mesma topologia, endereçamento IPv4/IPv6, autenticação HMAC-SHA-256 e `router-id`** da **Parte 1 (12)** serão reutilizados aqui sem reconstruir o cenário no EVE-NG.

```mermaid
graph LR
    PC1[VPCS-1<br/>10.11.1.10/24<br/>2001:db8:11:1::10/64] ---|Gi3: 10.11.1.1/24<br/>2001:db8:11:1::1/64| R01((R01<br/>Borda Origem))

    %% Caminho Superior (Original - 3 saltos até R07)
    R01 ---|Gi1: 10.12.0.0/30<br/>2001:db8:12::/64| R02((R02<br/>Trânsito A1))
    R02 ---|Gi2: 10.24.0.0/30<br/>2001:db8:24::/64| R04((R04<br/>Agregação A))
    R04 ---|Gi4: 10.47.0.0/30<br/>2001:db8:47::/64| R07((R07<br/>Borda Destino))

    %% Caminho Central (Core / Cruzamento para SIA e Redundância)
    R02 ---|Gi3: 10.23.0.0/30<br/>2001:db8:23::/64| R03((R03<br/>Core / Pivô))
    R03 ---|Gi5: 10.35.0.0/30<br/>2001:db8:35::/64| R05((R05<br/>Trânsito B1))

    %% Caminho Inferior (Alvo da Engenharia de Caminhos)
    R01 ---|Gi2: 10.13.0.0/30<br/>2001:db8:13::/64| R03
    R03 ---|Gi6: 10.36.0.0/30<br/>2001:db8:36::/64| R06((R06<br/>Agregação B))
    R05 ---|Gi6: 10.57.0.0/30<br/>2001:db8:57::/64| R07
    R06 ---|Gi7: 10.67.0.0/30<br/>2001:db8:67::/64| R07

    R07 ---|Gi1: 10.7.7.1/24<br/>2001:db8:7::1/64| PC2[VPCS-2<br/>10.7.7.10/24<br/>2001:db8:7::10/64]
```

> **Requisito antes de começar:** confirme que `VPC01` e `VPC02` ainda têm conectividade em IPv4 e IPv6 e que o `CSR1` (`R01`) vê `2 successors` para `10.7.7.0/24` e `2001:db8:7::/64` (via `Gi1` e `Gi2`).

![TOPOLOGIA](./Imagens/01.png)

---

## 2. Roteiro Visual da Parte 2 (O que vamos fazer)

```mermaid
flowchart TD
    A[Baseline Parte 1<br/>ECMP via R02 e R03] --> B[Fase 1: Engenharia de Caminhos<br/>Aumentar delay no caminho superior]
    B --> C[Captura Wireshark #1<br/>Update + mudança de métrica]
    C --> D[Fase 2: UCMP com variance<br/>Reincorporar caminho backup]
    D --> E[Fase 3: Filtragem de Rotas<br/>prefix-list + distribute-list]
    E --> F[Captura Wireshark #2<br/>Query / Reply em falha controlada]
    F --> G[Fase 4: Simulação SIA<br/>EIGRP Stub / Active-Time]
```

---

## 3. Por que fazer Engenharia de Caminhos? (Cenários Reais vs. Lab)

No estado inicial (ECMP), o `CSR1` divide o tráfego rumo a `10.7.7.0/24` e `2001:db8:7::/64` entre o caminho superior (`R01 → R02 → R04 → R07`) e o caminho inferior (`R01 → R03 → R05/R06 → R07`). Na **Fase 1**, vamos **penalizar o caminho superior (`R01 → R02`)** para forçar todo o tráfego a passar pelo **caminho inferior (`R01 → R03 → R05/R06 → R07`)**.

Mesmo que aqui a decisão seja didática, em **redes reais** essa manipulação é feita por motivos bem concretos:

- **Capacidade e SLA de links:** o enlace superior pode ser um link de backup, de menor banda real ou com maior latência/jitter (ex.: rádio/satélite vs. fibra), mesmo que ambos anunciem *bandwidth* nominal de `1 Gbps` em interfaces virtuais/Ethernet.
- **Custo financeiro:** links pagos por volume (MPLS/Internet burstable) são penalizados para manter o tráfego principal em enlaces de tarifa fixa.
- **Manutenção programada (Drenagem de tráfego):** antes de atualizar firmware ou trocar um equipamento no caminho `R02`/`R04`, o engenheiro aumenta o `delay` para drenar o tráfego suavemente sem derrubar a adjacência.
- **Assimetria e segurança (Firewall/IPS):** forçar o fluxo a passar por um caminho onde existem dispositivos de inspeção (no exemplo, `R03` como pivô/core), garantindo que o tráfego não contorne as políticas de segurança.

> **Por que mexer no `delay` e não no `bandwidth`?**
> No EIGRP, alterar `bandwidth` na interface também afeta QoS, SNMP e o limite de banda reservada para pacotes de controle do próprio EIGRP. Alterar apenas o **`delay`** (no `af-interface` do Named Mode) manipula somente a métrica do protocolo sem causar efeitos colaterais em outros subsistemas.

---

## 4. Fase 1 — Engenharia de Caminhos (Forçando o Caminho Inferior)

Vamos penalizar a interface `GigabitEthernet1` de `CSR1` (link para `R02`) aplicando um *delay* adicional em **ambas as famílias (IPv4 e IPv6)**. No Named Mode com **Wide Metrics**, o comando `delay` dentro de `af-interface` usa **picosegundos** (ou `delay` clássico na interface em dezenas de microssegundos — aqui usamos `af-interface` para manter o padrão do Named Mode).

### 4.1. Ponto de Captura no Wireshark #1 (Antes e Durante a Mudança)

> **Onde capturar:** enlace **`R01 Gi1 ↔ R02 Gi1`** e, se possível em outra janela, **`R01 Gi2 ↔ R03 Gi2`**.
> **Como fazer:**
>
> 1. Inicie a captura no EVE-NG **antes** de aplicar os comandos abaixo.
> 2. Aplique o filtro:
>
>    ```text
>    eigrp && (eigrp.opcode == 1 || eigrp.opcode == 3 || eigrp.opcode == 4)
>    ```
>
> 3. Aplique a configuração no `CSR1` e observe os pacotes **Update (`opcode 1`)** anunciando a nova métrica elevada e o recálculo imediato na rede.
> 4. **Imagem para salvar:** tire um print mostrando o **Update** IPv4/IPv6 com o TLV de métrica alterada e salve como `./Imagens/13_01_wireshark_delay_update.png`.

### 4.2. Configuração no `CSR1` (`R01`)

```iosxe
enable
configure terminal
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  af-interface GigabitEthernet1
   delay 500000000
  exit-af-interface
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  af-interface GigabitEthernet1
   delay 500000000
  exit-af-interface
 exit-address-family
!
end
```

> **Nota de compatibilidade (Named Mode vs. imagem IOS-XE):** A configuração via `af-interface` → `delay` é a **premissa teórica/documental esperada no EIGRP Named Mode** (centralizar parâmetros de interface dentro do `address-family`), porém **não é suportada/exposta no parser da imagem IOS-XE utilizada neste laboratório**. Por isso, na prática deste ambiente, o ajuste deve ser aplicado **diretamente em `interface GigabitEthernet1`** (e o valor deve respeitar o intervalo aceito pela CLI da interface, em vez de valores como `500000000`).

Então vamos utilizar a configuração compatível com a imagem utilizado neste laboratório.

```iosxe
enable
configure terminal
!
interface GigabitEthernet1
 delay 10000
!
end
```

**OBS:** no IOS-XE, o valor de delay na interface é informado em dezenas de microssegundos **(delay 10000 = 100.000 µs = 100 ms)**. Depois de configurar, valide com **`show interfaces GigabitEthernet1 | include DLY`** e confira a nova métrica em **`show eigrp address-family ipv4 topology`** e **`show eigrp address-family ipv6 topology`**.

![WIRESHARK](./Imagens/02.png)

![WIRESHARK](./Imagens/03.png)

```iosxe
CSR1#show interfaces GigabitEthernet1 | include DLY
  MTU 1500 bytes, BW 1000000 Kbit/sec, DLY 100000 usec,
CSR1#

CSR1#show eigrp address-family ipv4 topology
EIGRP-IPv4 VR(ENCOR_DUAL) Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.35.0.0/30, 1 successors, FD is 1966080
        via 10.13.0.2 (1966080/1310720), GigabitEthernet2
P 10.47.0.0/30, 1 successors, FD is 3276800
        via 10.13.0.2 (3276800/2621440), GigabitEthernet2
        via 10.12.0.2 (6555566080/1966080), GigabitEthernet1
P 10.255.0.6/32, 1 successors, FD is 2048000
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.7.7.0/24, 1 successors, FD is 3276800
        via 10.13.0.2 (3276800/2621440), GigabitEthernet2
        via 10.12.0.2 (6556221440/2621440), GigabitEthernet1
P 10.255.0.4/32, 1 successors, FD is 2703360
        via 10.13.0.2 (2703360/2048000), GigabitEthernet2
        via 10.12.0.2 (6554992640/1392640), GigabitEthernet1
P 10.57.0.0/30, 1 successors, FD is 2621440
        via 10.13.0.2 (2621440/1966080), GigabitEthernet2
P 10.13.0.0/30, 1 successors, FD is 1310720
        via Connected, GigabitEthernet2
P 10.255.0.1/32, 1 successors, FD is 163840
        via Connected, Loopback0
P 10.67.0.0/30, 1 successors, FD is 2621440
        via 10.13.0.2 (2621440/1966080), GigabitEthernet2
P 10.36.0.0/30, 1 successors, FD is 1966080
        via 10.13.0.2 (1966080/1310720), GigabitEthernet2
P 10.255.0.5/32, 1 successors, FD is 2048000
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.11.1.0/24, 1 successors, FD is 1310720
        via Connected, GigabitEthernet3
P 10.255.0.7/32, 1 successors, FD is 2703360
        via 10.13.0.2 (2703360/2048000), GigabitEthernet2
        via 10.12.0.2 (6555648000/2048000), GigabitEthernet1
P 10.23.0.0/30, 1 successors, FD is 1966080
        via 10.13.0.2 (1966080/1310720), GigabitEthernet2
        via 10.12.0.2 (6554910720/1310720), GigabitEthernet1
P 10.24.0.0/30, 1 successors, FD is 2621440
        via 10.13.0.2 (2621440/1966080), GigabitEthernet2
        via 10.12.0.2 (6554910720/1310720), GigabitEthernet1
P 10.12.0.0/30, 1 successors, FD is 6554255360
        via Connected, GigabitEthernet1
        via 10.13.0.2 (2621440/1966080), GigabitEthernet2
P 10.255.0.2/32, 1 successors, FD is 2048000
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
        via 10.12.0.2 (6554337280/163840), GigabitEthernet1
P 10.255.0.3/32, 1 successors, FD is 1392640
        via 10.13.0.2 (1392640/163840), GigabitEthernet2

CSR1#

CSR1#show eigrp address-family ipv6 topology
EIGRP-IPv6 VR(ENCOR_DUAL) Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2001:DB8:23::/64, 1 successors, FD is 1966080
        via FE80::3 (1966080/1310720), GigabitEthernet2
        via FE80::2 (6554910720/1310720), GigabitEthernet1
P 2001:DB8:7::/64, 1 successors, FD is 3276800
        via FE80::3 (3276800/2621440), GigabitEthernet2
        via FE80::2 (6556221440/2621440), GigabitEthernet1
P 2001:DB8:24::/64, 1 successors, FD is 2621440
        via FE80::3 (2621440/1966080), GigabitEthernet2
        via FE80::2 (6554910720/1310720), GigabitEthernet1
P 2001:DB8:57::/64, 1 successors, FD is 2621440
        via FE80::3 (2621440/1966080), GigabitEthernet2
P 2001:DB8:255::6/128, 1 successors, FD is 2048000
        via FE80::3 (2048000/1392640), GigabitEthernet2
P 2001:DB8:255::7/128, 1 successors, FD is 2703360
        via FE80::3 (2703360/2048000), GigabitEthernet2
        via FE80::2 (6555648000/2048000), GigabitEthernet1
P 2001:DB8:67::/64, 1 successors, FD is 2621440
        via FE80::3 (2621440/1966080), GigabitEthernet2
P 2001:DB8:12::/64, 1 successors, FD is 6554255360
        via Connected, GigabitEthernet1
        via FE80::3 (2621440/1966080), GigabitEthernet2
        via FE80::2 (6554910720/1310720), GigabitEthernet1
P 2001:DB8:47::/64, 1 successors, FD is 3276800
        via FE80::3 (3276800/2621440), GigabitEthernet2
        via FE80::2 (6555566080/1966080), GigabitEthernet1
P 2001:DB8:13::/64, 1 successors, FD is 1310720
        via Connected, GigabitEthernet2
P 2001:DB8:255::3/128, 1 successors, FD is 1392640
        via FE80::3 (1392640/163840), GigabitEthernet2
P 2001:DB8:35::/64, 1 successors, FD is 1966080
        via FE80::3 (1966080/1310720), GigabitEthernet2
P 2001:DB8:255::5/128, 1 successors, FD is 2048000
        via FE80::3 (2048000/1392640), GigabitEthernet2
P 2001:DB8:36::/64, 1 successors, FD is 1966080
        via FE80::3 (1966080/1310720), GigabitEthernet2
P 2001:DB8:255::1/128, 1 successors, FD is 163840
        via Connected, Loopback0
P 2001:DB8:255::4/128, 1 successors, FD is 2703360
        via FE80::3 (2703360/2048000), GigabitEthernet2
        via FE80::2 (6554992640/1392640), GigabitEthernet1
P 2001:DB8:11:1::/64, 1 successors, FD is 1310720
        via Connected, GigabitEthernet3
P 2001:DB8:255::2/128, 1 successors, FD is 2048000
        via FE80::3 (2048000/1392640), GigabitEthernet2
        via FE80::2 (6554337280/163840), GigabitEthernet1

CSR1#
```

### 4.3. Validação da Mudança de Caminho

Execute no `CSR1` e no `VPC02`:

```iosxe
show eigrp address-family ipv4 topology 10.7.7.0/24
show eigrp address-family ipv6 topology 2001:db8:7::/64
show ip route 10.7.7.0
show ipv6 route 2001:db8:7::/64
```

```vpc
vpc01> trace 10.7.7.10 -P 1
vpc01> trace 2001:db8:7::10
```

**O que confirmar:**

- O **Successor** único passa a ser `10.13.0.2` / `FE80::3` (`GigabitEthernet2`, via `R03`).
- O caminho via `10.12.0.2` / `FE80::2` (`GigabitEthernet1`, via `R02`) continua na tabela de topologia como **Feasible Successor** (se atender à *Feasibility Condition*: `RD < FD`).

> **📸 Instrução de Imagem 1 (`./Imagens/13_01_caminho_forcado_r03.png`):**
>
> Crie um infográfico no mesmo padrão visual claro/profissional da Parte 1 mostrando:
> 
> - **Antes (ECMP):** fluxo dividido 50%/50% entre `R01 → R02 → R04 → R07` e `R01 → R03 → R05/R06 → R07`.
> - **Depois (`delay` em `Gi1`):** `Gi1` marcado como *Backup / Feasible Successor (0% tráfego)* e `100%` do tráfego indo pelo caminho inferior via `R03`.

---

## 5. Fase 2 — UCMP com `variance` (Balanceamento Desigual)

Em vez de deixar o link superior (`R01 ↔ R02`) completamente ocioso, vamos ativar **UCMP (Unequal-Cost Load Balancing)** com o comando `variance` dentro de `topology base`.

### 5.1. Regra de Ouro do EIGRP para UCMP

```mermaid
flowchart LR
    A[Rota Backup<br/>via R02 / Gi1] --> B{RD_backup < FD_successor?<br/>Feasibility Condition}
    B -->|Não| X[Descartada<br/>risco de loop]
    B -->|Sim: Feasible Successor| C{Metric_backup < FD_successor * variance?}
    C -->|Não| Y[Apenas Backup<br/>Traffic Share = 0]
    C -->|Sim| Z[Instalada na RIB<br/>Balanceamento UCMP]
```

### 5.2. Configuração no `CSR1` (`R01`)

Primeiro, verifique o `FD` atual via `R03` e o `FD` do caminho via `R02` (`show eigrp address-family ipv4 topology 10.7.7.0/24`). Ajuste o multiplicador `variance` (exemplo: `variance 2` ou `variance 3`) para que a métrica via `R02` fique menor que `FD_successor × variance`:

```iosxe
enable
configure terminal
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  topology base
   variance 2
  exit-af-topology
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  topology base
   variance 2
  exit-af-topology
 exit-address-family
!
end
```

### 5.3. Validação de `traffic share count`

```iosxe
show ip route 10.7.7.0
show ipv6 route 2001:db8:7::/64
```

**O que observar:**

- Ambas as entradas (`Gi1` e `Gi2`) aparecem na tabela de roteamento com métricas **diferentes**, porém com `traffic share count` proporcional à razão entre elas (ex.: mais fluxos saindo por `Gi2`/`R03` e uma fração menor saindo por `Gi1`/`R02`).

```iosxe
CSR1#show ip route 10.7.7.0
Routing entry for 10.7.7.0/24
  Known via "eigrp 100", distance 90, metric 25600, type internal
  Redistributing via eigrp 100
  Last update from 10.13.0.2 on GigabitEthernet2, 00:01:20 ago
  Routing Descriptor Blocks:
  * 10.13.0.2, from 10.13.0.2, 00:01:20 ago, via GigabitEthernet2
      Route metric is 25600, traffic share count is 1
      Total delay is 40 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 3
CSR1#
CSR1#show ipv6 route 2001:db8:7::/64
Routing entry for 2001:DB8:7::/64
  Known via "eigrp 100", distance 90, metric 25600, type internal
  Route count is 1/1, share count 0
  Routing paths:
    FE80::3, GigabitEthernet2
      From FE80::3
      Last updated 00:01:40 ago

CSR1#
```

![VARIANCE](./Imagens/04.png)

---

## 6. Fase 3 — Filtragem de Rotas (`prefix-list` + `distribute-list`)

Para simular uma política onde **não queremos que a rede de destino da LAN (`10.7.7.0/24` / `2001:db8:7::/64`) seja aprendida via `R02`** (mas mantendo as demais rotas e adjacências intactas), aplicamos uma `prefix-list` com `distribute-list` na entrada (`in`) de `GigabitEthernet1` em `CSR1`.

### 6.1. Configuração no `CSR1` (`R01`)

```iosxe
enable
configure terminal
!
! IPv4 Prefix-List
ip prefix-list PL_DENY_LAN_R07_V4 seq 5 deny 10.7.7.0/24
ip prefix-list PL_DENY_LAN_R07_V4 seq 10 permit 0.0.0.0/0 le 32
!
! IPv6 Prefix-List
ipv6 prefix-list PL_DENY_LAN_R07_V6 seq 5 deny 2001:DB8:7::/64
ipv6 prefix-list PL_DENY_LAN_R07_V6 seq 10 permit ::/0 le 128
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  topology base
   distribute-list prefix PL_DENY_LAN_R07_V4 in GigabitEthernet1
  exit-af-topology
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  topology base
   distribute-list prefix-list PL_DENY_LAN_R07_V6 in GigabitEthernet1
  exit-af-topology
 exit-address-family
!
end
```

### 6.2. Validação da Filtragem

- `show eigrp address-family ipv4 topology 10.7.7.0/24`
- `show eigrp address-family ipv6 topology 2001:db8:7::/64`
- `show ip route 10.7.7.0`
- `show ipv6 route 2001:db8:7::/64`

```iosxe
CSR1#show eigrp address-family ipv4 topology 10.7.7.0/24
EIGRP-IPv4 VR(ENCOR_DUAL) Topology Entry for AS(100)/ID(1.1.1.1) for 10.7.7.0/24
  State is Passive, Query origin flag is 1, 1 Successor(s), FD is 3276800, RIB is 25600
  Descriptor Blocks:
  10.13.0.2 (GigabitEthernet2), from 10.13.0.2, Send flag is 0x0
      Composite metric is (3276800/2621440), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 40000000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 3
        Originating router is 7.7.7.7
CSR1#
CSR1#
CSR1#show eigrp address-family ipv6 topology 2001:db8:7::/64
EIGRP-IPv6 VR(ENCOR_DUAL) Topology Entry for AS(100)/ID(1.1.1.1) for 2001:DB8:7::/64
  State is Passive, Query origin flag is 1, 1 Successor(s), FD is 3276800, RIB is 25600
  Descriptor Blocks:
  FE80::3 (GigabitEthernet2), from FE80::3, Send flag is 0x0
      Composite metric is (3276800/2621440), route is Internal
      Vector metric:
        Minimum bandwidth is 1000000 Kbit
        Total delay is 40000000 picoseconds
        Reliability is 255/255
        Load is 1/255
        Minimum MTU is 1500
        Hop count is 3
        Originating router is 7.7.7.7
CSR1#
CSR1#
CSR1#show ip route 10.7.7.0
Routing entry for 10.7.7.0/24
  Known via "eigrp 100", distance 90, metric 25600, type internal
  Redistributing via eigrp 100
  Last update from 10.13.0.2 on GigabitEthernet2, 00:22:36 ago
  Routing Descriptor Blocks:
  * 10.13.0.2, from 10.13.0.2, 00:22:36 ago, via GigabitEthernet2
      Route metric is 25600, traffic share count is 1
      Total delay is 40 microseconds, minimum bandwidth is 1000000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 3
CSR1#
CSR1#
CSR1#show ipv6 route 2001:db8:7::/64
Routing entry for 2001:DB8:7::/64
  Known via "eigrp 100", distance 90, metric 25600, type internal
  Route count is 1/1, share count 0
  Routing paths:
    FE80::3, GigabitEthernet2
      From FE80::3
      Last updated 00:32:57 ago

CSR1#

```

**Resultado esperado:** a adjacência com `R02` (`Gi1`) continua **UP**, as *loopbacks* e redes `/30` continuam sendo aprendidas normalmente, mas `10.7.7.0/24` e `2001:db8:7::/64` passam a existir **exclusivamente via `R03` (`Gi2`)**.

> **Ponto de atenção (Troubleshooting):** após validar a filtragem, se você for simular a perda do caminho inferior na Fase 4, lembre-se de **remover** a `distribute-list` (ou testar com `10.255.0.7/32`) para poder observar a convergência completa.

---

## 7. Fase 4 — Comportamento de Query, Reply e Prevenção de SIA

Quando o EIGRP perde um **Successor** e não possui um **Feasible Successor** na tabela de topologia, a rota sai do estado **Passive (`P`)** para **Active (`A`)** e o roteador dispara **Queries** para todos os vizinhos.

### 7.1. Ponto de Captura no Wireshark #2 (Query / Reply em Tempo Real)

> **Onde capturar:** enlace **`R02 Gi3 ↔ R03 Gi3`** (pivô do cruzamento entre o caminho superior e o inferior).
> **Como fazer:**
>
> 1. Inicie a captura no link `R02 ↔ R03` e aplique o filtro:
>
>    ```text
>    eigrp && (eigrp.opcode == 3 || eigrp.opcode == 4 || eigrp.opcode == 10 || eigrp.opcode == 11)
>    ```
>
>    *(Opcodes: `3` = Query, `4` = Reply, `10` = SIA-Query, `11` = SIA-Reply.)*
> 2. No **`CSR7` (`R07`)**, derrube temporariamente a interface `Loopback0` (ou a interface de um dos enlaces de trânsito):
>
>    ```iosxe
>    configure terminal
>    interface Loopback0
>     shutdown
>    ```
>
> 3. No **`CSR3` (`R03`)**, observe a propagação imediata de **Query (`3`)** e **Reply (`4`)** em IPv4 e IPv6.

![WIRESHARK](./Imagens/05.png)

A captura em Dual-Stack já evidencia a troca de **Reply (`4`)** com autenticação **SHA256** e retirada/inalcançabilidade de rota tanto em IPv4 (`10.255.0.7/32`) quanto em IPv6 (`2001:db8:255::7/128`), mas ainda não fecha sozinha a progressão completa **Query (`3`) → Reply (`4`)** nem exibe o **SIA** no fio (já que SIA é um estado de convergência no roteador, não um *opcode* isolado). Para documentar o ciclo inteiro, combine o par de capturas com a verificação direta na CLI.

### Como visualizar SIA e estado Active na CLI (Named Mode)

```iosxe
show eigrp address-family ipv4 topology active
show eigrp address-family ipv6 topology active
show eigrp address-family ipv4 topology summary
show eigrp address-family ipv6 topology summary
show logging | include SIA|ACTIVE|EIGRP
```

- Na **topology active**, procure entradas fora de **Passive (estado Active / A ou SIA nos contadores/mensagens de stuck-in-active).**

- Em ambiente de laboratório, **debug eigrp fsm** (com cautela e undebug all ao finalizar) ajuda a registrar a transição para Active e eventual expiração do temporizador SIA.

```iosxe
CSR1#show eigrp address-family ipv4 topology active
EIGRP-IPv4 VR(ENCOR_DUAL) Topology Table for AS(100)/ID(1.1.1.1)

CSR1#show eigrp address-family ipv6 topology active
EIGRP-IPv6 VR(ENCOR_DUAL) Topology Table for AS(100)/ID(1.1.1.1)

CSR1#show eigrp address-family ipv4 topology summary
EIGRP-IPv4 VR(ENCOR_DUAL) Topology Table Summary for AS(100)/ID(1.1.1.1)
  Head serial 1, next serial 23
  17 routes, 0 pending replies, 0 dummies
  Enabled on 2 interfaces, 2 neighbors present on 2 interfaces
  Quiescent interfaces:
    Gi2
    Gi1
CSR1#show eigrp address-family ipv6 topology summary
EIGRP-IPv6 VR(ENCOR_DUAL) Topology Table Summary for AS(100)/ID(1.1.1.1)
  Head serial 1, next serial 27
  17 routes, 0 pending replies, 0 dummies
  Enabled on 2 interfaces, 2 neighbors present on 2 interfaces
  Quiescent interfaces:
    Gi2
    Gi1
CSR1#show logging | include SIA|ACTIVE|EIGRP
*Dec 26 02:33:21.671: %DUAL-5-NBRCHANGE: EIGRP-IPv6 100: Neighbor FE80::3 (GigabitEthernet2) is up: new adjacency
*Dec 26 02:33:21.907: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.13.0.2 (GigabitEthernet2) is up: new adjacency
*Dec 26 02:33:27.241: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is up: new adjacency
*Dec 26 02:33:31.223: %DUAL-5-NBRCHANGE: EIGRP-IPv6 100: Neighbor FE80::2 (GigabitEthernet1) is up: new adjacency
*Dec 26 02:43:37.678: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is resync: intf route configuration changed
*Dec 26 02:44:58.892: %DUAL-5-NBRCHANGE: EIGRP-IPv6 100: Neighbor FE80::2 (GigabitEthernet1) is resync: intf route configuration changed
*Dec 26 03:04:41.251: %DUAL-5-NBRCHANGE: EIGRP-IPv6 100: Neighbor FE80::2 (GigabitEthernet1) is resync: intf route configuration changed
CSR1#
```

**O que cada comando confirma**  

- **`topology active (IPv4 e IPv6)`**: vazio, ou seja, não há rotas presas em estado Active agora.

- **`topology summary (IPv4 e IPv6):`** 0 pending replies, 17 routes e interfaces Gi1 e Gi2 marcadas como Quiescent (tabela estável e sem consultas abertas).

- **`show logging:`** mostra adjacências estáveis com CSR2 (10.12.0.2 / FE80::2) e CSR3 (10.13.0.2 / FE80::3) e os resyncs esperados após alterações de política/rota em Gi1 — nenhum evento de SIA ou queda de vizinhança.

### 7.2. Limitando o Domínio de Query com `eigrp stub`

Em redes reais, para evitar **SIA (Stuck in Active)** e tempestades de *Query*, roteadores de borda sem trânsito são configurados como **`eigrp stub`** (recebendo apenas rotas conectadas/sumarizadas e **não** sendo consultados em Queries).

```iosxe
! Exemplo conceitual (aplique apenas se testar um nó folha):
router eigrp ENCOR_DUAL
 address-family ipv4 unicast autonomous-system 100
  eigrp stub connected summary
 exit-address-family
 address-family ipv6 unicast autonomous-system 100
  eigrp stub connected summary
 exit-address-family
```

- **`debug eigrp fsm`**

```iosxe
CSR1#debug eigrp fsm
EIGRP Finite State Machine debugging is on
CSR1#
*Dec 26 03:25:24.010: DUAL: AS(100) rcvquery: 2001:DB8:255::7/128 via FE80::2 from FE80::2 metric 72057594037927935/72057594037927935, RD is 2703360 for tid 0
*Dec 26 03:25:24.010: DUAL: AS(100) Send REPLY(r1/n1) about 2001:DB8:255::7/128 to FE80::2 for tid 0
*Dec 26 03:25:24.010: DUAL: AS(100) rcvquery: 2001:DB8:255::7/128 via FE80::3 from FE80::3 metric 72057594037927935/72057594037927935, RD is 2703360 for tid 0
*Dec 26 03:25:24.010: EIGRP-IPv6(100): Find FS for dest 2001:DB8:255::7/128. FD is 2703360, RD is 2703360 on tid 0
*Dec 26 03:25:24.010: EIGRP-IPv6(100):  FE80::3 metric 72057594037927935/72057594037927935
*Dec 26 03:25:24.010: EIGRP-IPv6(100):  FE80::2 metric 72057594037927935/72057594037927935 not found Dmin is 72057594037927935
*Dec 26 03:25:24.010: DUAL: AS(100) Peer total 2 stub 0 template 2 for tid 0
*Dec 26 03:25:24.011: DUAL: AS(100) Dest 2001:DB8:255::7/128 entering active state for tid 0.
*Dec 26 03:25:24.011: EIGRP-IPv6(100): Set reply-status table. Count is 1.
*Dec 26 03:25:24.011: EIGRP-IPv6(100): Doing split horizon on GigabitEthernet2
*Dec 26 03:25:24.011: DUAL: AS(100) Going from state 1 to state 3
*Dec 26 03:25:24.011: DUAL: AS(100) rcvquery: 10.255.0.7/32 via 10.12.0.2 from 10.12.0.2 metric 72057594037927935/72057594037927935, RD is 2703360 for tid 0
*Dec 26 03:25:24.012: DUAL: AS(100) Send REPLY(r1/n1) about 10.255.0.7/32 to 10.12.0.2 for tid 0
*Dec 26 03:25:24.012: DUAL: AS(100) rcvquery: 10.255.0.7/32 via 10.13.0.2 from 10.13.0.2 metric 72057594037927935/72057594037927935, RD is 2703360 for tid 0
*Dec 26 03:25:24.012: EIGRP-IPv4(100): Find FS for dest 10.255.0.7/32. FD is 2703360, RD is 2703360 on tid 0
*Dec 26 03:25:24.012: EIGRP-IPv4(100):  10.13.0.2 metric 72057594037927935/72057594037927935
*Dec 26 03:25:24.012: EIGRP-IPv4(100):  10.12.0.2 metric 72057594037927935/72057594037927935 not found Dmin is 72057594037927935
*Dec 26 03:25:24.012: DUAL: AS(100) Peer total 2 stub 0 template 2 for tid 0
*Dec 26 03:25:24.012: DUAL: AS(100) Dest 10.255.0.7/32 entering active state for tid 0.
*Dec 26 03:25:24.012: EIGRP-IPv4(100): Set reply-status table. Count is 1.
*Dec 26 03:25:24.012: EIGRP-IPv4(100): Doing split horizon on GigabitEthernet2
*Dec 26 03:25:24.012: DUAL: AS(100) Going from state 1 to state 3
*Dec 26 03:25:24.043: EIGRP-IPv6(100): rcvreply: 2001:DB8:255::7/128 via FE80::2 metric 72057594037927935/72057594037927935 for tid 0
*Dec 26 03:25:24.044: EIGRP-IPv6(100): reply count is 1
*Dec 26 03:25:24.044: DUAL: AS(100) Clearing handle 1, count now 0
*Dec 26 03:25:24.044: DUAL: AS(100) Freeing reply status table
*Dec 26 03:25:24.044: EIGRP-IPv6(100): Find FS for dest 2001:DB8:255::7/128. FD is 72057594037927935, RD is 72057594037927935 on tid 0found
*Dec 26 03:25:24.044: DUAL: AS(100) Send REPLY(r1/n1) about 2001:DB8:255::7/128 to FE80::3 for tid 0
*Dec 26 03:25:24.044: DUAL: AS(100) Removing dest 2001:DB8:255::7/128, nexthop FE80::2
*Dec 26 03:25:24.044: DUAL: AS(100) Going from state 3 to state 1
*Dec 26 03:25:24.047: EIGRP-IPv4(100): rcvreply: 10.255.0.7/32 via 10.12.0.2 metric 72057594037927935/72057594037927935 for tid 0
*Dec 26 03:25:24.047: EIGRP-IPv4(100): reply count is 1
*Dec 26 03:25:24.047: DUAL: AS(100) Clearing handle 1, count now 0
*Dec 26 03:25:24.047: DUAL: AS(100) Freeing reply status table
*Dec 26 03:25:24.047: EIGRP-IPv4(100): Find FS for dest 10.255.0.7/32. FD is 72057594037927935, RD is 72057594037927935 on tid 0found
*Dec 26 03:25:24.047: DUAL: AS(100) Send REPLY(r1/n1) about 10.255.0.7/32 to 10.13.0.2 for tid 0
*Dec 26 03:25:24.047: DUAL: AS(100) Removing dest 10.255.0.7/32, nexthop 10.12.0.2
*Dec 26 03:25:24.047: DUAL: AS(100) Going from state 3 to state 1
*Dec 26 03:25:24.059: DUAL: AS(100) Removing dest 2001:DB8:255::7/128, nexthop FE80::3
*Dec 26 03:25:24.059: DUAL: AS(100) No routes.  Flushing dest 2001:DB8:255::7/128
*Dec 26 03:25:24.063: DUAL: AS(100) Removing dest 10.255.0.7/32, nexthop 10.13.0.2
*Dec 26 03:25:24.063: DUAL: AS(100) No routes.  Flushing dest 10.255.0.7/32
CSR1#undebug all
All possible debugging has been turned off
CSR1#

```

O `debug eigrp fsm` registra a convergência **saudável e rápida** (sem SIA) para `2001:DB8:255::7/128` e `10.255.0.7/32` em Dual-Stack, em cerca de 53 ms:

- **Recepção de Query e entrada em Active:** o CSR1 recebe `rcvquery` de `FE80::2`/`FE80::3` (IPv6) e `10.12.0.2`/`10.13.0.2` (IPv4) com métrica infinita (`72057594037927935`), não encontra Feasible Successor, entra em `active state` e envia `REPLY` mantendo *split horizon* em `GigabitEthernet2`.
- **Fechamento do ciclo e flush:** os vizinhos respondem (`rcvreply`), a tabela de *reply-status* é zerada (`count now 0` / `Freeing reply status table`), o CSR1 propaga o `REPLY` adiante e remove/faz `Flushing` dos destinos sem rotas restantes.

> **Cuidado nesta topologia:** como `R02`–`R06` são roteadores de trânsito, **não** configure `eigrp stub` neles em produção — isso bloquearia o anúncio das redes atrás deles. O comando é ideal para o `R01` ou `R07` caso fossem pontas sem caminhos alternativos.

---

## 8. Tabela Consolidada de Filtros Wireshark (Parte 2)

| Etapa do Lab           | Link de Captura     | Filtro Wireshark (compatível)                                                                         | O que evidenciar                                                                                      |
| :---                   | :---                | :---                                                                                                  | :---                                                                                                  |
| **Fase 1 (Delay)**     | `R01 Gi1 ↔ R02 Gi1` | `eigrp && (eigrp.opcode == 1 \|\| eigrp.opcode == 3 \|\| eigrp.opcode == 4)`                          | Pacote **Update (`1`)** propagando nova métrica após alterar `delay`.                                 |
| **Fase 2 (UCMP)**      | `R01 Gi1 ↔ R02 Gi1` | `icmp \|\| icmpv6`                                                                                    | Fluxo contínuo de `ping`/tráfego entre `VPC01` e `VPC02` sem perda durante `variance`.                |
| **Fase 3 (Filtro)**    | `R01 Gi1 ↔ R02 Gi1` | `eigrp && eigrp.opcode == 1`                                                                          | Confirmação de que a adjacência permanece ativa (`Hello`) enquanto prefixos são filtrados localmente. |
| **Fase 4 (Query/SIA)** | `R02 Gi3 ↔ R03 Gi3` | `eigrp && (eigrp.opcode == 3 \|\| eigrp.opcode == 4 \|\| eigrp.opcode == 10 \|\| eigrp.opcode == 11)` | Propagação de **Query (`3`)** e **Reply (`4`)** em Dual-Stack ao derrubar `Lo0` em `R07`.             |

---

## 9. Checklist de Encerramento da Parte 2 (13)

- [ ] Mesma topologia da Parte 1 validada antes das alterações.
- [ ] Engenharia de caminhos aplicada via `delay` em `af-interface GigabitEthernet1` (`R01`), desviando o tráfego para `R03`.
- [ ] Captura Wireshark `./Imagens/13_01_wireshark_delay_update.png` salva.
- [ ] Infográfico `./Imagens/13_01_caminho_forcado_r03.png` salvo.
- [ ] Balanceamento desigual **UCMP (`variance`)** testado e `traffic share count` documentado em IPv4 e IPv6.
- [ ] Infográfico `./Imagens/13_02_ucmp_variance_rib.png` salvo.
- [ ] Filtragem de `10.7.7.0/24` e `2001:db8:7::/64` via `prefix-list` + `distribute-list` validada sem derrubar adjacência.
- [ ] Simulação de **Query/Reply** realizada e captura `./Imagens/13_03_wireshark_query_reply.png` salva.
- [ ] Configurações restauradas ou salvas em branch/tag conforme o padrão do repositório.

