# 12 — EIGRP Named Mode Dual-Stack (Parte 1: Base, IPv6 e Autenticação)

> **Escopo do Módulo (CCNP 350-401 ENCOR)**
> Esta é a **Parte 1 de 2** do laboratório de EIGRP em pilha dupla (Dual-Stack IPv4/IPv6) utilizando **EIGRP Named Mode**. O objetivo aqui é consolidar a infraestrutura base com **7 roteadores (`R01`–`R07`)**, *loopbacks* dedicadas, **2 hosts VPCS** para validação de *data plane*, comparação direta *Classic vs. Named*, autenticação **HMAC-SHA-256** e inspeção de pacotes no **Wireshark**.

---

## 1. Arquitetura e Topologia (7 Roteadores + 2 VPCS)

A topologia utiliza **7 roteadores** para permitir múltiplos caminhos de trânsito com *hop counts* assimétricos (que serão explorados na **Parte 2** com ECMP/UCMP e filtragem), além de **2 VPCS** nas extremidades (`R01` e `R07`) para testes reais de `ping` e `trace`.

```mermaid
graph LR
    PC1[VPCS-1<br/>10.11.1.10/24<br/>2001:db8:11:1::10/64] ---|Gi3: 10.11.1.1/24<br/>2001:db8:11:1::1/64| R01((R01<br/>Borda Origem))

    %% Caminho Superior (2 hops até R07 via R02 -> R04 -> R07)
    R01 ---|Gi1: 10.12.0.0/30<br/>2001:db8:12::/64| R02((R02<br/>Trânsito A1))
    R02 ---|Gi2: 10.24.0.0/30<br/>2001:db8:24::/64| R04((R04<br/>Agregação A))
    R04 ---|Gi4: 10.47.0.0/30<br/>2001:db8:47::/64| R07((R07<br/>Borda Destino))

    %% Caminho Central (Core / Cruzamento para SIA e Redundância)
    R02 ---|Gi3: 10.23.0.0/30<br/>2001:db8:23::/64| R03((R03<br/>Core / Pivô))
    R03 ---|Gi5: 10.35.0.0/30<br/>2001:db8:35::/64| R05((R05<br/>Trânsito B1))

    %% Caminho Inferior (3 hops via R01 -> R03 -> R06 -> R07)
    R01 ---|Gi2: 10.13.0.0/30<br/>2001:db8:13::/64| R03
    R03 ---|Gi6: 10.36.0.0/30<br/>2001:db8:36::/64| R06((R06<br/>Agregação B))
    R05 ---|Gi6: 10.57.0.0/30<br/>2001:db8:57::/64| R07
    R06 ---|Gi7: 10.67.0.0/30<br/>2001:db8:67::/64| R07

    R07 ---|Gi1: 10.7.7.1/24<br/>2001:db8:7::1/64| PC2[VPCS-2<br/>10.7.7.10/24<br/>2001:db8:7::10/64]
```

![TOPOLOGIA](./Imagens/01.png)

---

## 2. Plano de Endereçamento Dual-Stack

### 2.1. Loopbacks (`Lo0`) e Router-IDs

| Roteador | Papel         | Router-ID | Loopback 0 (IPv4) | Loopback 0 (IPv6)     |
| :---     | :---          | :---      | :---              | :---                  |
| **R01**  | Borda Origem  | `1.1.1.1` | `10.255.0.1/32`   | `2001:db8:255::1/128` |
| **R02**  | Trânsito A1   | `2.2.2.2` | `10.255.0.2/32`   | `2001:db8:255::2/128` |
| **R03**  | Core / Pivô   | `3.3.3.3` | `10.255.0.3/32`   | `2001:db8:255::3/128` |
| **R04**  | Agregação A   | `4.4.4.4` | `10.255.0.4/32`   | `2001:db8:255::4/128` |
| **R05**  | Trânsito B1   | `5.5.5.5` | `10.255.0.5/32`   | `2001:db8:255::5/128` |
| **R06**  | Agregação B   | `6.6.6.6` | `10.255.0.6/32`   | `2001:db8:255::6/128` |
| **R07**  | Borda Destino | `7.7.7.7` | `10.255.0.7/32`   | `2001:db8:255::7/128` |

### 2.2. Redes de LAN (VPCS) e Enlaces Ponto a Ponto

| Segmento / Enlace                | Sub-rede IPv4  | Sub-rede IPv6 (GUA)  | Observação                         |
| :---                             | :---           | :---                 | :---                               |
| **LAN Origem (`R01 ↔ VPCS-1`)**  | `10.11.1.0/24` | `2001:db8:11:1::/64` | GW `R01`: `.1` / `::1`             |
| **LAN Destino (`R07 ↔ VPCS-2`)** | `10.7.7.0/24`  | `2001:db8:7::/64`    | GW `R07`: `.1` / `::1`             |
| `R01 Gi1 ↔ R02 Gi1`              | `10.12.0.0/30` | `2001:db8:12::/64`   | `.1`/`::1` = R01, `.2`/`::2` = R02 |
| `R01 Gi2 ↔ R03 Gi2`              | `10.13.0.0/30` | `2001:db8:13::/64`   | `.1`/`::1` = R01, `.2`/`::2` = R03 |
| `R02 Gi2 ↔ R04 Gi2`              | `10.24.0.0/30` | `2001:db8:24::/64`   | `.1`/`::1` = R02, `.2`/`::2` = R04 |
| `R02 Gi3 ↔ R03 Gi3`              | `10.23.0.0/30` | `2001:db8:23::/64`   | `.1`/`::1` = R02, `.2`/`::2` = R03 |
| `R03 Gi5 ↔ R05 Gi5`              | `10.35.0.0/30` | `2001:db8:35::/64`   | `.1`/`::1` = R03, `.2`/`::2` = R05 |
| `R03 Gi6 ↔ R06 Gi6`              | `10.36.0.0/30` | `2001:db8:36::/64`   | `.1`/`::1` = R03, `.2`/`::2` = R06 |
| `R04 Gi4 ↔ R07 Gi4`              | `10.47.0.0/30` | `2001:db8:47::/64`   | `.1`/`::1` = R04, `.2`/`::2` = R07 |
| `R05 Gi6 ↔ R07 Gi6`              | `10.57.0.0/30` | `2001:db8:57::/64`   | `.1`/`::1` = R05, `.2`/`::2` = R07 |
| `R06 Gi7 ↔ R07 Gi7`              | `10.67.0.0/30` | `2001:db8:67::/64`   | `.1`/`::1` = R06, `.2`/`::2` = R07 |

> **Boa prática de IPv6:** Utilize endereços *Link-Local* fixos (`fe80::1` para `R01`, `fe80::2` para `R02`, etc.) em todas as interfaces de trânsito. Isso facilita drasticamente a leitura de `show ipv6 eigrp neighbors` e `show ipv6 route`.

### 2.3. Endereçamentos (VPCS) e Gateways

| Dispositivo    | Interface | IPv4 / Máscara  | Gateway IPv4 | IPv6 / Prefixo         | Gateway IPv6       |
| :---           | :---      | :---            | :---         | :---                   | :---               |
| **CSR1** (LAN) | `Gi3`     | `10.11.1.1/24`  | —            | `2001:db8:11:1::1/64`  | —                  |
| **VPC01**      | `eth0`    | `10.11.1.10/24` | `10.11.1.1`  | `2001:db8:11:1::10/64` | `2001:db8:11:1::1` |
| **CSR7** (LAN) | `Gi1`     | `10.7.7.1/24`   | —            | `2001:db8:7::1/64`     | —                  |
| **VPC02**      | `eth0`    | `10.7.7.10/24`  | `10.7.7.1`   | `2001:db8:7::10/64`    | `2001:db8:7::1`    |

---

## 3. Comparativo Rápido: Classic Mode vs. Named Mode (IPv4 e IPv6)

Para consolidar o blueprint sem precisar criar um laboratório duplicado apenas para sintaxe:

| Recurso               | Classic Mode (IPv4)                     | Classic Mode (IPv6)                      | Named Mode (Dual-Stack)                                 |
| :---                  | :---                                    | :---                                     | :---                                                    |
| **Processo**          | `router eigrp <AS>`                     | `ipv6 router eigrp <AS>`                 | `router eigrp <NAME>`                                   |
| **Ativação**          | Comando `network`                       | Por interface (`ipv6 eigrp <AS>`)        | `address-family ipv4/ipv6 unicast`                      |
| **Estado inicial**    | Ativo por padrão                        | Requer `no shutdown`                     | Ativo por família                                       |
| **Autenticação**      | Na interface (`ip authentication ...`)  | Na interface (`ipv6 authentication ...`) | Centralizada em `af-interface` (suporta `hmac-sha-256`) |
| **Wide Metrics**      | Não suportado (32 bits)                 | Não suportado (32 bits)                  | Habilitado por padrão (64 bits)                         |
| **Passive-Interface** | Dentro de `router eigrp`                | Dentro de `ipv6 router eigrp`            | Dentro de `af-interface`                                |

---

## 4. Configuração Base (Exemplo: `CSR1` — Borda Origem)

Neste laboratório utilizamos o **EIGRP Named Mode** porque ele unifica IPv4 e IPv6 em um único processo (`router eigrp ENCOR_DUAL`), habilita *wide metrics* (64 bits) por padrão e centraliza políticas como autenticação **HMAC-SHA-256** e `passive-interface` dentro de `af-interface`.

A principal mudança em relação ao **Classic Mode** está na forma de ativar o protocolo:

- **Classic Mode (IPv4):** utiliza processos separados (`router eigrp 100`) e o comando `network` para selecionar as interfaces.
  - **Classic Mode (IPv6):** exige um processo próprio (`ipv6 router eigrp 100`) com `no shutdown`, e a ativação é feita **diretamente em cada interface** (`ipv6 eigrp 100`).
- **Named Mode (Dual-Stack):** concentra tudo em `address-family ipv4/ipv6 unicast`. No IPv4, continuamos usando `network`; no IPv6, todas as interfaces com IPv6 ativo entram automaticamente no processo (usamos `shutdown` em `af-interface` apenas se quisermos excluir alguma).

![EIGRP](./Imagens/02.png)

### 4.1. Key-Chain para Autenticação HMAC-SHA-256

```iosxe
ena
!
conf t
!
hostname CSR1
!
key chain KC_EIGRP_DUAL
 key 1
  key-string CCNP_ENCOR_2026
  cryptographic-algorithm hmac-sha-256
  end
wr
```

### 4.2. Interfaces (Dual-Stack + Link-Local Estático)

```iosxe
ena
!
conf t
!
ipv6 unicast-routing
!
interface Loopback0
 ip address 10.255.0.1 255.255.255.255
 ipv6 address 2001:db8:255::1/128
!
interface GigabitEthernet1
 description Link_to_R02
 ip address 10.12.0.1 255.255.255.252
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:12::1/64
 no shutdown
!
interface GigabitEthernet2
 description Link_to_R03
 ip address 10.13.0.1 255.255.255.252
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:13::1/64
 no shutdown
!
interface GigabitEthernet3
 description LAN_VPCS1
 ip address 10.11.1.1 255.255.255.0
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:11:1::1/64
 no shutdown
!
end
wr
```

### 4.3. Processo EIGRP Named Mode Dual-Stack (`CSR1`)

```iosxe
ena
!
conf t
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface Loopback0
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet3
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  network 10.11.1.0 0.0.0.255
  network 10.12.0.0 0.0.0.3
  network 10.13.0.0 0.0.0.3
  network 10.255.0.1 0.0.0.0
  eigrp router-id 1.1.1.1
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface Loopback0
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet3
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  eigrp router-id 1.1.1.1
 exit-address-family
 end
wr
```

*(Replique a mesma estrutura em `CSR2`–`CSR7` ajustando `router-id`, `passive-interface` apenas em `R07` na LAN do `VPCS-2` e os blocos `network` no IPv4. No IPv6, o Named Mode habilita automaticamente todas as interfaces com IPv6 ativo — use `shutdown` em `af-interface` se precisar excluir alguma interface.)*

**Observação:**

### 1. Ativação das interfaces

- **IPv4:** Utiliza-se o comando `network` com endereço de rede e wildcard para selecionar as interfaces participantes do EIGRP.
- **IPv6:** No Named Mode, as interfaces já participam do EIGRP por padrão. O comando `no shutdown`, dentro de `af-interface`, é o comportamento padrão e pode aparecer explicitamente no `show running-config`. Para desativar o EIGRP na interface, utiliza-se `shutdown`.

### 2. Passive Interface

A recomendação é configurar todas as interfaces como passivas (`passive-interface default`) e liberar somente aquelas que precisam formar adjacências (`no passive-interface`). Isso reduz a exposição desnecessária do protocolo e evita a formação de vizinhanças indesejadas.

### 3. Interfaces Loopback

As interfaces Loopback devem permanecer em modo passive, pois não precisam formar adjacências EIGRP nem enviar mensagens Hello. Entretanto, seus prefixos continuam sendo anunciados na tabela de roteamento dos vizinhos por meio das interfaces EIGRP ativas.

Essa prática vale tanto para IPv4 quanto para IPv6.

<details>
<summary><strong>Ver resposta / Configurações de R02 a R07</strong></summary>

**CSR2**

```iosxe
ena
conf t
!
hostname CSR2
!
! Habilitar Roteamento IPv6
!
ipv6 unicast-routing
!
! Criar chave de autenticacao
!
key chain KC_EIGRP_DUAL
 key 1
  key-string CCNP_ENCOR_2026
   cryptographic-algorithm hmac-sha-256
   exit
!
! Configuracao Pilha Dupla das Interfaces
!
interface Loopback0
 ip address 10.255.0.2 255.255.255.255
 ipv6 address 2001:DB8:255::2/128
!
interface GigabitEthernet1
 description Link_to_CSR1
 ip address 10.12.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:12::2/64
!
interface GigabitEthernet2
 description Link_to_CSR4
 ip address 10.24.0.1 255.255.255.252
 negotiation auto
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:24::1/64
!
interface GigabitEthernet3
 description Link_to_CSR3
 ip address 10.23.0.1 255.255.255.252
 negotiation auto
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:23::1/64
!
! Configuracao Roteamento EIGRP
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface Loopback0
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet3
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  network 10.12.0.0 0.0.0.3
  network 10.23.0.0 0.0.0.3
  network 10.24.0.0 0.0.0.3
  network 10.255.0.2 0.0.0.0
  eigrp router-id 2.2.2.2
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface Loopback0
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet3
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  eigrp router-id 2.2.2.2
 exit-address-family
 exit
!
!
end
wr
```

**CSR3**

```iosxe
enable
configure terminal
!
hostname CSR3
!
! Habilitando Roteamento IPv6
!
ipv6 unicast-routing
!
! Configurando Chave de Autenticacao
!
key chain KC_EIGRP_DUAL
 key 1
  key-string CCNP_ENCOR_2026
   cryptographic-algorithm hmac-sha-256
!
! Configuracao de Interfaces Pilha Dupla
!
interface Loopback0
 ip address 10.255.0.3 255.255.255.255
 ipv6 address 2001:DB8:255::3/128
!
interface GigabitEthernet2
 description Link_to_CSR1
 ip address 10.13.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::3 link-local
 ipv6 address 2001:DB8:13::2/64
!
interface GigabitEthernet3
 description Link_to_CSR2
 ip address 10.23.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::3 link-local
 ipv6 address 2001:DB8:23::2/64
!
interface GigabitEthernet5
 description Link_to_CSR5
 ip address 10.35.0.1 255.255.255.252
 negotiation auto
 ipv6 address FE80::3 link-local
 ipv6 address 2001:DB8:35::1/64
 no mop enabled
 no mop sysid
!
interface GigabitEthernet6
 description Link_to_CSR6
 ip address 10.36.0.1 255.255.255.252
 negotiation auto
 ipv6 address FE80::3 link-local
 ipv6 address 2001:DB8:36::1/64
 no mop enabled
 no mop sysid
!
! Configuracao Roteamento EIGRP
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet3
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet5
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet6
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  network 10.13.0.0 0.0.0.3
  network 10.23.0.0 0.0.0.3
  network 10.35.0.0 0.0.0.3
  network 10.36.0.0 0.0.0.3
  network 10.255.0.3 0.0.0.0
  eigrp router-id 3.3.3.3
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet3
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet5
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet6
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  eigrp router-id 3.3.3.3
 exit-address-family
 exit
!
!
end
wr
```

**CSR4**  

```iosxe
enable
configure terminal
!
hostname CSR4
!
! Ativando Roteamento IPv6
!
ipv6 unicast-routing
!
! Configurando Chave de Autenticacao
!
key chain KC_EIGRP_DUAL
 key 1
  key-string CCNP_ENCOR_2026
   cryptographic-algorithm hmac-sha-256
!
! Configurando Interfaces em Pilha Dupla
!
interface Loopback0
 ip address 10.255.0.4 255.255.255.255
 ipv6 address 2001:DB8:255::4/128
!
interface GigabitEthernet2
 description Link_to_CSR2
 ip address 10.24.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::4 link-local
 ipv6 address 2001:DB8:24::2/64
!
interface GigabitEthernet4
 description Link_to_CSR7
 ip address 10.47.0.1 255.255.255.252
 negotiation auto
 ipv6 address FE80::4 link-local
 ipv6 address 2001:DB8:47::1/64
!
! Configurando Roteamento EIGRP
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet4
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  network 10.24.0.0 0.0.0.3
  network 10.47.0.0 0.0.0.3
  network 10.255.0.4 0.0.0.0
  eigrp router-id 4.4.4.4
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet2
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet4
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  eigrp router-id 4.4.4.4
 exit-address-family
 exit
!
end
wr
```

**CSR5**  

```iosxe
enable
configure terminal
!
hostname CSR5
!
! Habilitando Roteamento IPv6
!
ipv6 unicast-routing
!
! Configurando Chave de Autenticacao
!
key chain KC_EIGRP_DUAL
 key 1
  key-string CCNP_ENCOR_2026
   cryptographic-algorithm hmac-sha-256
!
! Configurando Interfaces Pilha Dupla
!
interface Loopback0
 ip address 10.255.0.5 255.255.255.255
 ipv6 address 2001:DB8:255::5/128
!
interface GigabitEthernet5
 description Link_to_CSR3
 ip address 10.35.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::5 link-local
 ipv6 address 2001:DB8:35::2/64
!
interface GigabitEthernet6
 description Link_to_CSR7
 ip address 10.57.0.1 255.255.255.252
 negotiation auto
 ipv6 address FE80::5 link-local
 ipv6 address 2001:DB8:57::1/64
!
! Configurando Roteamento EIGRP
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet5
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet6
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  network 10.35.0.0 0.0.0.3
  network 10.57.0.0 0.0.0.3
  network 10.255.0.5 0.0.0.0
  eigrp router-id 5.5.5.5
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet5
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet6
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  eigrp router-id 5.5.5.5
 exit-address-family
 exit
end
wr
```

**CSR6**  

```iosxe
enable
configure terminal
!
hostname CSR6
!
ipv6 unicast-routing
!
key chain KC_EIGRP_DUAL
 key 1
  key-string CCNP_ENCOR_2026
   cryptographic-algorithm hmac-sha-256
!
interface Loopback0
 ip address 10.255.0.6 255.255.255.255
 ipv6 address 2001:DB8:255::6/128
!
interface GigabitEthernet6
 description Link_to_CSR3
 ip address 10.36.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::6 link-local
 ipv6 address 2001:DB8:36::2/64
!
interface GigabitEthernet7
 description Link_to_CSR7
 ip address 10.67.0.1 255.255.255.252
 negotiation auto
 ipv6 address FE80::6 link-local
 ipv6 address 2001:DB8:67::1/64
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet6
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet7
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  network 10.36.0.0 0.0.0.3
  network 10.67.0.0 0.0.0.3
  network 10.255.0.6 0.0.0.0
  eigrp router-id 6.6.6.6
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet6
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet7
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  eigrp router-id 6.6.6.6
 exit-address-family
 exit
!
end
wr
```

**CSR7**  

```iosxe
ena
conf t
!
hostname CSR7
!
ipv6 unicast-routing
!
key chain KC_EIGRP_DUAL
 key 1
  key-string CCNP_ENCOR_2026
   cryptographic-algorithm hmac-sha-256
!
interface Loopback0
 ip address 10.255.0.7 255.255.255.255
 ipv6 address 2001:DB8:255::7/128
!
interface GigabitEthernet1
 description LAN_VPCS2
 ip address 10.7.7.1 255.255.255.0
 negotiation auto
 ipv6 address FE80::7 link-local
 ipv6 address 2001:DB8:7::1/64
!
interface GigabitEthernet4
 description Link_to_CSR4
 ip address 10.47.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::7 link-local
 ipv6 address 2001:DB8:47::2/64
!
interface GigabitEthernet6
 description Link_to_CSR5
 ip address 10.57.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::7 link-local
 ipv6 address 2001:DB8:57::2/64
!
interface GigabitEthernet7
 description Link_to_CSR6
 ip address 10.67.0.2 255.255.255.252
 negotiation auto
 ipv6 address FE80::7 link-local
 ipv6 address 2001:DB8:67::2/64
!
router eigrp ENCOR_DUAL
 !
 address-family ipv4 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface Loopback0
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet1
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet4
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet6
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet7
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  network 10.7.7.0 0.0.0.255
  network 10.47.0.0 0.0.0.3
  network 10.57.0.0 0.0.0.3
  network 10.67.0.0 0.0.0.3
  network 10.255.0.7 0.0.0.0
  eigrp router-id 7.7.7.7
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 100
  !
  af-interface default
   authentication mode hmac-sha-256 KC_EIGRP_DUAL
   passive-interface
  exit-af-interface
  !
  af-interface Loopback0
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet1
   passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet4
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet6
   no passive-interface
  exit-af-interface
  !
  af-interface GigabitEthernet7
   no passive-interface
  exit-af-interface
  !
  topology base
  exit-af-topology
  eigrp router-id 7.7.7.7
 exit-address-family
 exit
!
end
wr
```

</details>

---

## 5. Validação via CLI e VPCS

```mermaid
flowchart TD
    A[Configuração Aplicada em R01–R07] --> B{show ip/ipv6 eigrp neighbors}
    B -->|Estável| C{show ip/ipv6 route eigrp}
    B -->|Flap / Down| D[Checar Key-Chain, AS e Link-Local]
    C -->|Rotas Lo0 e LAN presentes| E[Testar ping/trace VPCS-1 ↔ VPCS-2]
    E -->|Sucesso IPv4 e IPv6| F[Avançar para Captura Wireshark]
```

### Comandos essenciais de verificação

```iosxe
show eigrp address-family ipv4 neighbors
show eigrp address-family ipv6 neighbors
show eigrp address-family ipv4 topology
show eigrp address-family ipv6 topology
show ip route eigrp
show ipv6 route eigrp
```

Nesta primeira parte, estamos com as configurações padrão. Então vamos realizar alguns testes básicos para comprovar o funcionamento do nosso cenário base.

- **Teste de ping de `VPC02` para `VPC01`**

```vpc
vpc02> ping 10.11.1.10

84 bytes from 10.11.1.10 icmp_seq=1 ttl=60 time=4.770 ms
84 bytes from 10.11.1.10 icmp_seq=2 ttl=60 time=3.549 ms
84 bytes from 10.11.1.10 icmp_seq=3 ttl=60 time=4.038 ms
84 bytes from 10.11.1.10 icmp_seq=4 ttl=60 time=4.060 ms
84 bytes from 10.11.1.10 icmp_seq=5 ttl=60 time=3.563 ms

vpc02> ping 2001:db8:11:1::10

2001:db8:11:1::10 icmp6_seq=1 ttl=56 time=4.159 ms
2001:db8:11:1::10 icmp6_seq=2 ttl=56 time=3.742 ms
2001:db8:11:1::10 icmp6_seq=3 ttl=56 time=3.504 ms
2001:db8:11:1::10 icmp6_seq=4 ttl=56 time=3.764 ms
2001:db8:11:1::10 icmp6_seq=5 ttl=56 time=3.140 ms

vpc02>
```

Os testes confirmam conectividade ponta a ponta em Dual-Stack entre **VPC02 e VPC01** (0% de perda e latência baixa, entre ~3,1 ms e ~4,8 ms):

- **IPv4 (10.11.1.10)**: respostas ICMP válidas com ttl=60, indicando convergência do EIGRP Named Mode e encaminhamento correto entre as LANs.
- **IPv6 (2001:db8:11:1::10)**: respostas ICMPv6 válidas com ttl=56 (Hop Limit), validando roteamento GUA, adjacências via link-local e autenticação hmac-sha-256 sem bloqueios.  
</br>  

- **Traceroute de `VPC02` para `VPC01`**

```vpc
vpc02> trace 10.11.1.10 -P 1
trace to 10.11.1.10, 8 hops max (ICMP), press Ctrl+C to stop
 1   10.7.7.1   0.711 ms  0.471 ms  0.466 ms
 2   10.47.0.1   1.334 ms  1.130 ms  1.438 ms
 3   10.24.0.1   2.640 ms  1.874 ms  2.305 ms
 4   10.12.0.1   2.637 ms  2.724 ms  2.595 ms
 5   10.11.1.10   3.288 ms  3.157 ms  3.256 ms

vpc02> trace 2001:db8:11:1::10

trace to 2001:db8:11:1::10, 64 hops max
 1 2001:db8:7::1   1.380 ms  1.188 ms  1.356 ms
 2 2001:db8:47::1   2.177 ms  1.614 ms  1.679 ms
 3 2001:db8:24::1   2.288 ms  2.388 ms  2.937 ms
 4 2001:db8:12::1   4.496 ms  2.890 ms  3.241 ms
 5 2001:db8:11:1::10   3.669 ms  3.214 ms  3.525 ms

vpc02>
```

O traceroute confirma que o encaminhamento de `VPC02` para `VPC01` segue exatamente pelo caminho superior (menor métrica/custo, VPC02 --> CSR7 --> CSR4 --> CSR2 --> CSR1 --> VPC01) em **5 saltos** (incluindo o destino), tanto em IPv4 quanto em IPv6:
  
- **IPv4 (`trace 10.11.1.10 -P 1`):** passa por `10.7.7.1` (gateway `CSR7`), `10.47.0.1` (`CSR4`), `10.24.0.1` (`CSR2`) e `10.12.0.1` (`CSR1`) até alcançar `10.11.1.10` (`VPC01`), usando ICMP (`-P 1`).
- **IPv6 (`trace 2001:db8:11:1::10`):** espelha o mesmo trajeto em Dual-Stack via `2001:db8:7::1`, `2001:db8:47::1`, `2001:db8:24::1` e `2001:db8:12::1` até `2001:db8:11:1::10`, sem loops ou desvios.
</br>

- Agora vamos entrar em **CSR1** e realizar os testes:

- **`show eigrp address-family ipv4 neighbors`**
- **`show eigrp address-family ipv6 neighbors`**

```iosxe
CSR1#show eigrp address-family ipv4 neighbors
EIGRP-IPv4 VR(ENCOR_DUAL) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   10.13.0.2               Gi2                      14 00:23:26    1   100  0  28
0   10.12.0.2               Gi1                      11 00:23:31    1   100  0  24
CSR1#
CSR1#show eigrp address-family ipv6 neighbors
EIGRP-IPv6 VR(ENCOR_DUAL) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   Link-local address:     Gi2                      11 00:23:45    1   100  0  25
    FE80::3
0   Link-local address:     Gi1                      11 00:23:49  332  1992  0  26
    FE80::2
CSR1#
```

As saídas confirmam que as adjacências EIGRP Named Mode (`VR(ENCOR_DUAL)`, AS `100`) estão estáveis em Dual-Stack no `CSR1`, sem filas pendentes (`Q Cnt = 0`) e com autenticação `hmac-sha-256` validada:

- **IPv4:** vizinhanças ativas com `CSR2` (`10.12.0.2` em `Gi1`) e `CSR3` (`10.13.0.2` em `Gi2`), `Hold` dentro do esperado e `SRTT` baixo (`1 ms`).
- **IPv6:** pares formados pelos endereços *link-local* estáticos `FE80::2` (`Gi1`) e `FE80::3` (`Gi2`), com `SRTT` mais alto em `Gi1` (`332 ms` / `RTO 1992 ms`), sem quedas ou retransmissões.
</br>

- **`show eigrp address-family ipv4 topology`**
- **`show eigrp address-family ipv6 topology`**

```iosxe
CSR1#show eigrp address-family ipv4 topology
EIGRP-IPv4 VR(ENCOR_DUAL) Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 10.35.0.0/30, 1 successors, FD is 1966080
        via 10.13.0.2 (1966080/1310720), GigabitEthernet2
P 10.47.0.0/30, 1 successors, FD is 2621440
        via 10.12.0.2 (2621440/1966080), GigabitEthernet1
P 10.255.0.6/32, 1 successors, FD is 2048000
        via 10.13.0.2 (2048000/1392640), GigabitEthernet2
P 10.7.7.0/24, 2 successors, FD is 3276800
        via 10.12.0.2 (3276800/2621440), GigabitEthernet1
        via 10.13.0.2 (3276800/2621440), GigabitEthernet2
P 10.255.0.4/32, 1 successors, FD is 2048000
        via 10.12.0.2 (2048000/1392640), GigabitEthernet1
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
P 10.255.0.7/32, 2 successors, FD is 2703360
        via 10.12.0.2 (2703360/2048000), GigabitEthernet1
        via 10.13.0.2 (2703360/2048000), GigabitEthernet2
P 10.23.0.0/30, 2 successors, FD is 1966080
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
        via 10.13.0.2 (1966080/1310720), GigabitEthernet2
P 10.24.0.0/30, 1 successors, FD is 1966080
        via 10.12.0.2 (1966080/1310720), GigabitEthernet1
P 10.12.0.0/30, 1 successors, FD is 1310720
        via Connected, GigabitEthernet1
P 10.255.0.2/32, 1 successors, FD is 1392640
        via 10.12.0.2 (1392640/163840), GigabitEthernet1
P 10.255.0.3/32, 1 successors, FD is 1392640
        via 10.13.0.2 (1392640/163840), GigabitEthernet2

CSR1#


CSR1#show eigrp address-family ipv6 topology
EIGRP-IPv6 VR(ENCOR_DUAL) Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2001:DB8:23::/64, 2 successors, FD is 1966080
        via FE80::2 (1966080/1310720), GigabitEthernet1
        via FE80::3 (1966080/1310720), GigabitEthernet2
P 2001:DB8:7::/64, 2 successors, FD is 3276800
        via FE80::2 (3276800/2621440), GigabitEthernet1
        via FE80::3 (3276800/2621440), GigabitEthernet2
P 2001:DB8:24::/64, 1 successors, FD is 1966080
        via FE80::2 (1966080/1310720), GigabitEthernet1
P 2001:DB8:57::/64, 1 successors, FD is 2621440
        via FE80::3 (2621440/1966080), GigabitEthernet2
P 2001:DB8:255::6/128, 1 successors, FD is 2048000
        via FE80::3 (2048000/1392640), GigabitEthernet2
P 2001:DB8:255::7/128, 2 successors, FD is 2703360
        via FE80::2 (2703360/2048000), GigabitEthernet1
        via FE80::3 (2703360/2048000), GigabitEthernet2
P 2001:DB8:67::/64, 1 successors, FD is 2621440
        via FE80::3 (2621440/1966080), GigabitEthernet2
P 2001:DB8:12::/64, 1 successors, FD is 1310720
        via Connected, GigabitEthernet1
P 2001:DB8:47::/64, 1 successors, FD is 2621440
        via FE80::2 (2621440/1966080), GigabitEthernet1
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
P 2001:DB8:255::4/128, 1 successors, FD is 2048000
        via FE80::2 (2048000/1392640), GigabitEthernet1
P 2001:DB8:11:1::/64, 1 successors, FD is 1310720
        via Connected, GigabitEthernet3
P 2001:DB8:255::2/128, 1 successors, FD is 1392640
        via FE80::2 (1392640/163840), GigabitEthernet1

CSR1#
```

As tabelas de topologia do `CSR1` mostram que todas as redes internas e *loopbacks* do laboratório convergiram em estado **Passive (`P`)**, sem rotas em `Active` ou `Query`:

- **IPv4 e IPv6 espelhados:** os mesmos prefixos, *Feasible Distances* (FD) e *Reported Distances* (RD) aparecem em ambas as famílias, confirmando simetria no *Named Mode* (`ENCOR_DUAL`, AS `100`).
- **ECMP em rotas-chave:** prefixos como `10.7.7.0/24` / `2001:db8:7::/64`, `10.255.0.7/32` / `2001:db8:255::7/128` e `10.23.0.0/30` / `2001:db8:23::/64` exibem **2 sucessores** com métricas iguais via `Gi1` (`CSR2` / `FE80::2`) e `Gi2` (`CSR3` / `FE80::3`).
- **Métricas de 64 bits:** os valores na ordem de `10^5`–`10^6` refletem as *wide metrics* habilitadas por padrão no *Named Mode*.
</br>

- **`show ip route eigrp`**
- **`show ipv6 route eigrp`**

```iosxe
CSR1#show ip route eigrp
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

      10.0.0.0/8 is variably subnetted, 21 subnets, 3 masks
D        10.7.7.0/24 [90/25600] via 10.13.0.2, 00:24:53, GigabitEthernet2
                     [90/25600] via 10.12.0.2, 00:24:53, GigabitEthernet1
D        10.23.0.0/30 [90/15360] via 10.13.0.2, 00:25:05, GigabitEthernet2
                      [90/15360] via 10.12.0.2, 00:25:05, GigabitEthernet1
D        10.24.0.0/30 [90/15360] via 10.12.0.2, 00:25:05, GigabitEthernet1
D        10.35.0.0/30 [90/15360] via 10.13.0.2, 00:25:05, GigabitEthernet2
D        10.36.0.0/30 [90/15360] via 10.13.0.2, 00:25:05, GigabitEthernet2
D        10.47.0.0/30 [90/20480] via 10.12.0.2, 00:25:01, GigabitEthernet1
D        10.57.0.0/30 [90/20480] via 10.13.0.2, 00:24:58, GigabitEthernet2
D        10.67.0.0/30 [90/20480] via 10.13.0.2, 00:24:54, GigabitEthernet2
D        10.255.0.2/32 [90/10880] via 10.12.0.2, 00:25:05, GigabitEthernet1
D        10.255.0.3/32 [90/10880] via 10.13.0.2, 00:25:05, GigabitEthernet2
D        10.255.0.4/32 [90/16000] via 10.12.0.2, 00:25:01, GigabitEthernet1
D        10.255.0.5/32 [90/16000] via 10.13.0.2, 00:24:58, GigabitEthernet2
D        10.255.0.6/32 [90/16000] via 10.13.0.2, 00:24:54, GigabitEthernet2
D        10.255.0.7/32 [90/21120] via 10.13.0.2, 00:24:53, GigabitEthernet2
                       [90/21120] via 10.12.0.2, 00:24:53, GigabitEthernet1
CSR1#

CSR1#show ipv6 route eigrp
IPv6 Routing Table - default - 22 entries
Codes: C - Connected, L - Local, S - Static, U - Per-user Static route
       B - BGP, R - RIP, H - NHRP, I1 - ISIS L1
       I2 - ISIS L2, IA - ISIS interarea, IS - ISIS summary, D - EIGRP
       EX - EIGRP external, ND - ND Default, NDp - ND Prefix, DCE - Destination
       NDr - Redirect, RL - RPL, O - OSPF Intra, OI - OSPF Inter
       OE1 - OSPF ext 1, OE2 - OSPF ext 2, ON1 - OSPF NSSA ext 1
       ON2 - OSPF NSSA ext 2, la - LISP alt, lr - LISP site-registrations
       ld - LISP dyn-eid, lA - LISP away, a - Application
D   2001:DB8:7::/64 [90/25600]
     via FE80::3, GigabitEthernet2
     via FE80::2, GigabitEthernet1
D   2001:DB8:23::/64 [90/15360]
     via FE80::2, GigabitEthernet1
     via FE80::3, GigabitEthernet2
D   2001:DB8:24::/64 [90/15360]
     via FE80::2, GigabitEthernet1
D   2001:DB8:35::/64 [90/15360]
     via FE80::3, GigabitEthernet2
D   2001:DB8:36::/64 [90/15360]
     via FE80::3, GigabitEthernet2
D   2001:DB8:47::/64 [90/20480]
     via FE80::2, GigabitEthernet1
D   2001:DB8:57::/64 [90/20480]
     via FE80::3, GigabitEthernet2
D   2001:DB8:67::/64 [90/20480]
     via FE80::3, GigabitEthernet2
D   2001:DB8:255::2/128 [90/10880]
     via FE80::2, GigabitEthernet1
D   2001:DB8:255::3/128 [90/10880]
     via FE80::3, GigabitEthernet2
D   2001:DB8:255::4/128 [90/16000]
     via FE80::2, GigabitEthernet1
D   2001:DB8:255::5/128 [90/16000]
     via FE80::3, GigabitEthernet2
D   2001:DB8:255::6/128 [90/16000]
     via FE80::3, GigabitEthernet2
D   2001:DB8:255::7/128 [90/21120]
     via FE80::3, GigabitEthernet2
     via FE80::2, GigabitEthernet1
CSR1#
```

As tabelas de rotas do `CSR1` confirmam que as melhores rotas aprendidas via EIGRP (`D`, distância administrativa `90`) foram instaladas no *data plane* em Dual-Stack, espelhando exatamente o que estava na tabela de topologia:

- **Paridade IPv4/IPv6:** todos os prefixos remotos (`10.7.7.0/24` / `2001:db8:7::/64`, enlaces `/30` e *loopbacks* `10.255.0.2–7/32` / `2001:db8:255::2–7/128`) estão presentes com as mesmas métricas.
- **Balanceamento ECMP:** rotas como `10.7.7.0/24` / `2001:db8:7::/64`, `10.23.0.0/30` / `2001:db8:23::/64` e `10.255.0.7/32` / `2001:db8:255::7/128` possuem dois *next-hops* de custo igual (`Gi1` via `10.12.0.2`/`FE80::2` e `Gi2` via `10.13.0.2`/`FE80::3`).
- **Próximo-salto IPv6:** todas as rotas EIGRP IPv6 apontam para endereços *link-local* (`FE80::2` e `FE80::3`), mantendo a consistência com o desenho e as adjacências.

---

## 6. Guia de Captura e Filtros no Wireshark

Capture no enlace **`R01 Gi1 ↔ R02 Gi1`** (ou **`R01 Gi2 ↔ R03 Gi2`**) para observar a convivência de IPv4 (`224.0.0.10`) e IPv6 (`FF02::A`) no mesmo link.

| Evidência                          | Filtro Wireshark (validado)       | O que capturar e observar                                                                                                                              |
| :---                               | :---                              | :---                                                                                                                                                   |
| **`01_wireshark_dual_hello.png`**  | `eigrp && eigrp.opcode == 5`      | Pacotes **Hello** de IPv4 (`224.0.0.10`) e IPv6 (`FF02::A`) lado a lado; confirme origem *Link-Local* (`fe80::1`/`fe80::2`) no IPv6.                   |
| **`02_wireshark_auth_sha256.png`** | `eigrp && eigrp.opcode in {5, 1}` | Expanda **Cisco EIGRP > Authentication SHA256** em um **Hello** ou **Update** e mostre `Key ID: 1` e o `Digest` (tanto no pacote IPv4 quanto no IPv6). |
| **`03_wireshark_ipv6_only.png`**   | `ipv6 && eigrp`                   | Isola exclusivamente o tráfego EIGRP IPv6 (`FF02::A`), útil para validar *TLVs* de rotas `2001:db8:...`.                                               |
| **`04_wireshark_query_sia.png`**   | `eigrp.opcode in {3, 4, 10, 11}`  | Opcional para teste rápido: derrube temporariamente `R02 Gi2` (`shutdown`) e capture **Query (3)** / **Reply (4)** propagando pelo `R03`.              |

> **Dica de Markdown:** O operador `in {5 1}` evita o uso de `\|\|` em tabelas Markdown e funciona diretamente nas versões modernas do Wireshark.

![WIRESHARK](./Imagens/01_wireshark_dual_hello.png)
  
![WIRESHARK](./Imagens/02_wireshark_auth_sha256.png)
  
![WIRESHARK](./Imagens/02_wireshark_auth_sha256.png)

![WIRESHARK](./Imagens/04_wireshark_query_sia.png)

---

## 7. Checklist de Encerramento da Parte 1 (12)

- [ ] Topologia de 7 roteadores (`R01–R07`) e 2 VPCS subida no EVE-NG.
- [ ] Adjacências IPv4 e IPv6 estáveis com autenticação `hmac-sha-256` em `af-interface`.
- [ ] Conectividade ponta a ponta validada via `ping` e `trace` entre `VPCS-1` e `VPCS-2` (IPv4 e IPv6) e entre `Lo0` de `R01` e `R07`.
- [ ] Capturas do Wireshark salvas em `./Imagens/` (`01_wireshark_dual_hello.png`, `02_wireshark_auth_sha256.png` e `03_wireshark_ipv6_only.png`).
- [ ] Pronto para iniciar a **Parte 2 (13)**: ECMP vs. UCMP (`variance`), filtragem de rotas (`distribute-list`/`prefix-list`), manipulação de `delay` e *troubleshooting* de Query/SIA em Dual-Stack.

Com a base Dual-Stack, a autenticação `hmac-sha-256` e as evidências do Wireshark concluídas, o laboratório está pronto para a **Parte 2 (13)**. Os próximos focos serão forçar e comparar balanceamento **ECMP vs. UCMP** (`variance` e ajuste de `delay`), aplicar filtragem de rotas (`distribute-list` e `prefix-list`) e validar o comportamento de **Query/SIA** em IPv4 e IPv6.