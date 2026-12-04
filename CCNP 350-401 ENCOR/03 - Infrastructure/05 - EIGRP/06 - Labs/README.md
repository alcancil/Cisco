# Layer 3 Infrastructure: EIGRP (Parte 05 — Laboratórios de Troubleshooting) — Descoberta, Adjacência, K-Values e Validação Operacional

- [Layer 3 Infrastructure: EIGRP (Parte 05 — Laboratórios de Troubleshooting) — Descoberta, Adjacência, K-Values e Validação Operacional](#layer-3-infrastructure-eigrp-parte-05--laboratórios-de-troubleshooting--descoberta-adjacência-k-values-e-validação-operacional)
  - [🎯 Objetivo e Escopo Técnico na Trilha CCNP ENCOR (350-401)](#-objetivo-e-escopo-técnico-na-trilha-ccnp-encor-350-401)
  - [Montagem dos Equipamentos, Organização de Topologias e Endereçamento Base](#montagem-dos-equipamentos-organização-de-topologias-e-endereçamento-base)
    - [1. Metodologia de Troubleshooting](#1-metodologia-de-troubleshooting)
    - [2. Equipamentos, Cabeamento e Endereçamento IP Inicial](#2-equipamentos-cabeamento-e-endereçamento-ip-inicial)
  - [Método Operacional (Funcionamento → Falha → Correção)](#método-operacional-funcionamento--falha--correção)
  - [Lab 04 — Descoberta de Vizinhos: passive-interface e Sub-rede Comum (IPv4)](#lab-04--descoberta-de-vizinhos-passive-interface-e-sub-rede-comum-ipv4)
    - [1. Funcionamento Base e Validação Inicial](#1-funcionamento-base-e-validação-inicial)
    - [Cenário A](#cenário-a)
    - [Quebra Controlada (Injeção de Falha)](#quebra-controlada-injeção-de-falha)
    - [Diagnóstico e Correção](#diagnóstico-e-correção)
    - [Cenário B](#cenário-b)
    - [Quebra Controlada (Injeção de Falha)](#quebra-controlada-injeção-de-falha-1)
    - [Diagnóstico e Correção](#diagnóstico-e-correção-1)
  - [Lab 05 — Domínio de Roteamento: AS Number Mismatch](#lab-05--domínio-de-roteamento-as-number-mismatch)
    - [1. Funcionamento Base e Validação Inicial](#1-funcionamento-base-e-validação-inicial-1)
    - [2. Quebra Controlada (Injeção de Falha)](#2-quebra-controlada-injeção-de-falha)
    - [3. Diagnóstico e Correção](#3-diagnóstico-e-correção)
  - [Lab 06 — Coeficientes de Métrica: K-Values Mismatch](#lab-06--coeficientes-de-métrica-k-values-mismatch)
    - [1. Funcionamento Base e Validação Inicial](#1-funcionamento-base-e-validação-inicial-2)
    - [2. Quebra Controlada (Injeção de Falha)](#2-quebra-controlada-injeção-de-falha-1)
    - [3. Diagnóstico e Correção](#3-diagnóstico-e-correção-1)
  - [Lab 07 — Segurança no Enlace: Autenticação Divergente](#lab-07--segurança-no-enlace-autenticação-divergente)
    - [1. Funcionamento Base e Validação Inicial](#1-funcionamento-base-e-validação-inicial-3)
    - [2. Quebra Controlada (Injeção de Falha)](#2-quebra-controlada-injeção-de-falha-2)
    - [3. Diagnóstico e Correção](#3-diagnóstico-e-correção-2)
  - [Lab 08 — Comportamento em Prova e Produção: Timers Assimétricos](#lab-08--comportamento-em-prova-e-produção-timers-assimétricos)
    - [1. Funcionamento Base e Validação Inicial](#1-funcionamento-base-e-validação-inicial-4)
    - [2. Quebra Controlada (Ajuste Assimétrico de Timers)](#2-quebra-controlada-ajuste-assimétrico-de-timers)
    - [3. Diagnóstico e Ajuste Seguro](#3-diagnóstico-e-ajuste-seguro)
  - [Matriz Consolidada de Troubleshooting e Comandos de Verificação](#matriz-consolidada-de-troubleshooting-e-comandos-de-verificação)
  - [🧪 Próximos Passos](#-próximos-passos)

## 🎯 Objetivo e Escopo Técnico na Trilha CCNP ENCOR (350-401)

Este guia apresenta laboratórios práticos de diagnóstico e correção de falhas no **EIGRP** (tópico **3.2.a** do **CCNP ENCOR 350-401**), partindo da distinção operacional entre descoberta de vizinhança, formação de adjacência e cálculo de métrica por coeficientes `K`.

A estrutura atende engenheiros e analistas de redes, infraestrutura e automação na validação de comportamentos de protocolo, oferece roteiros objetivos para instrutores e alunos em laboratório e fornece evidências técnicas claras para avaliações de competência em roteamento dinâmico.

## Montagem dos Equipamentos, Organização de Topologias e Endereçamento Base

### 1. Metodologia de Troubleshooting

Como o foco desta etapa é validar **vizinhança, adjacência e parâmetros de negociação EIGRP**, o laboratório utiliza uma topologia ponto a ponto direta entre dois roteadores (`R01` e `R02`), sem interfaces *Loopback* adicionais, mantendo apenas a interface física de interligação ativa. O ciclo de validação segue rigorosamente a sequência: **construir o estado funcional → injetar a falha → diagnosticar os sintomas → restaurar a operação**.

### 2. Equipamentos, Cabeamento e Endereçamento IP Inicial

* **Equipamentos:** Dois roteadores virtuais **Cisco CSR1000v** (ou **Cisco IOSv**) identificados como `R01` e `R02` no **EVE-NG**, dimensionados com recursos adequados à imagem escolhida (ex.: 1 vCPU e 1–2 GB de RAM por nó).
* **Cabeamento no EVE-NG:** Conecte diretamente a interface `Gi1` (`GigabitEthernet1`) de `R01` à interface `Gi1` (`GigabitEthernet1`) de `R02`, isolando o enlace de qualquer rede de gerenciamento externo.
* **Endereçamento IP e configuração base:** Rede `10.12.0.0/24` (`255.255.255.0`), com `R01` configurado em `10.12.0.1/24` e `R02` em `10.12.0.2/24`, ambos operando no `EIGRP AS 100` e com interfaces *Loopback* configuradas nos nós.  
  
**OBS:** Manter uma interface Loopback configurada é uma boa prática porque ela fornece um endereço IP estável — que não cai junto com interfaces físicas — para Router-ID de protocolos de roteamento, gerenciamento remoto, túneis e testes de alcançabilidade de controle sem depender do estado de um enlace específico.

![TOPOLOGIA](./Imagens/01.png)

Agora vou deixar aqui a configuração base para depois analisarmos o comportamento do **EIGRP**.

- **R01**  
  
```iosx
! Entra no modo de configuração global
configure terminal
!
! Define o nome do dispositivo
hostname R01
!
! Configura a interface Loopback0 como referência estável de Router-ID e testes
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
exit
!
! Configura a interface física de interconexão ponto a ponto com o R02
interface GigabitEthernet1
 ip address 10.12.0.1 255.255.255.252
 no shutdown
exit
!
! Inicia a instância do EIGRP em Named Mode (nome local da instância: AS100)
router eigrp AS100
 !
 ! Define a família de endereços IPv4 Unicast e o Autonomous System 100
 address-family ipv4 unicast autonomous-system 100
  !
  ! Bloqueia o envio e recebimento de pacotes Hello em todas as interfaces por padrão
  af-interface default
   passive-interface
  exit-af-interface
  !
  ! Habilita explicitamente a troca de pacotes Hello e formação de adjacência na Gi1
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  !
  ! Garante que a Loopback0 não fique em modo passivo no processo
  af-interface Loopback0
   no passive-interface
  exit-af-interface
  !
  ! Acessa a base de topologia para parâmetros de métrica e roteamento
  topology base
  exit-af-topology
  !
  ! Anuncia o prefixo /32 da interface Loopback0 no EIGRP
  network 1.1.1.1 0.0.0.0
  !
  ! Anuncia a sub-rede /30 da interface GigabitEthernet1 no EIGRP
  network 10.12.0.0 0.0.0.3
  !
  ! Fixa manualmente o Router-ID do roteador para estabilidade do protocolo
  eigrp router-id 1.1.1.1
 exit-address-family
exit
!
! Retorna ao modo privilegiado e salva a configuração na NVRAM
end
write memory
```

- **R02**

```iosx

! Entra no modo de configuração global
configure terminal
!
! Define o nome do dispositivo
hostname R02
!
! Configura a interface Loopback0 como referência estável de Router-ID e testes
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
exit
!
! Configura a interface física de interconexão ponto a ponto com o R01
interface GigabitEthernet1
 ip address 10.12.0.2 255.255.255.252
 no shutdown
exit
!
! Inicia a instância do EIGRP em Named Mode (nome local da instância: AS100)
router eigrp AS100
 !
 ! Define a família de endereços IPv4 Unicast e o Autonomous System 100
 address-family ipv4 unicast autonomous-system 100
  !
  ! Bloqueia o envio e recebimento de pacotes Hello em todas as interfaces por padrão
  af-interface default
   passive-interface
  exit-af-interface
  !
  ! Habilita explicitamente a troca de pacotes Hello e formação de adjacência na Gi1
  af-interface GigabitEthernet1
   no passive-interface
  exit-af-interface
  !
  ! Garante que a Loopback0 não fique em modo passivo no processo
  af-interface Loopback0
   no passive-interface
  exit-af-interface
  !
  ! Acessa a base de topologia para parâmetros de métrica e roteamento
  topology base
  exit-af-topology
  !
  ! Anuncia o prefixo /32 da interface Loopback0 no EIGRP
  network 2.2.2.2 0.0.0.0
  !
  ! Anuncia a sub-rede /30 da interface GigabitEthernet1 no EIGRP
  network 10.12.0.0 0.0.0.3
  !
  ! Fixa manualmente o Router-ID do roteador para estabilidade do protocolo
  eigrp router-id 2.2.2.2
 exit-address-family
exit
!
! Retorna ao modo privilegiado e salva a configuração na NVRAM
end
write memory
```

## Método Operacional (Funcionamento → Falha → Correção)

Todos os laboratórios utilizam a topologia ponto a ponto em linha entre `R01` e `R02` (`GigabitEthernet1` em ambos os roteadores, sub-rede `10.12.0.0/24`, com `R01` em `10.12.0.1/24` e `R02` em `10.12.0.2/24`, operando no `AS 100` e sem interfaces *Loopback*).

```mermaid
flowchart LR
    R01["R01 (CSR1000v)<br/>Gi1: 10.12.0.1/24<br/>LOOPBACK0: 1.1.1.1 /30<br/>AS 100"] <-- "Enlace Ponto a Ponto<br/>Hello: 224.0.0.10" --> R02["R02 (CSR1000v)<br/>Gi1: 10.12.0.2/24<br/>LOOPBACK0: 2.2.2.2 /30<br/>AS 100"]
```

Cada laboratório segue três fases fixas:

1. **Funcionamento Base:** Estabelece a condição operacional íntegra e registra a evidência de funcionamento normal.
2. **Quebra Controlada:** Aplica uma alteração específica para provocar a falha ou o comportamento esperado em bancada.
3. **Diagnóstico e Correção:** Isola a causa raiz com comandos `show` e `debug`, restaura a operação íntegra e comprova a convergência.

![DIAGNÓSTICO](./Imagens/02.png)

Agora vamos entrar em **R01** e ligar o whireshark na interface **G1**. Vamos desligar a interface com o comando shutdown.
  
Vamos capturar o primeiro pacato com o seguinte filtro: **´eigrp`**

![WIRESHARK](./Imagens/03.png)

- A captura mostra pacotes **EIGRP Hello** (`Opcode: Hello (5)`, `Sequence: 0`, `Acknowledge: 0`, sem flags ativas) enviados em multicast (`224.0.0.10`, MAC `01:00:5e:00:00:0a`) a cada ~5s pela origem `10.12.0.2` (`R02`) no **AS 100**, com `Hold Time` de **15s** e parâmetros padrão (**K1=1, K2=0, K3=1, K4=0, K5=0, K6=0**). Como `R01` teve a interface desligada, apenas `R02` transmite *Hellos* no enlace sem resposta nem troca de *Updates*.A captura mostra pacotes **EIGRP Hello** (`Opcode: Hello (5)`, `Sequence: 0`, `Acknowledge: 0`, sem flags ativas) enviados em multicast (`224.0.0.10`, MAC `01:00:5e:00:00:0a`) a cada ~5s pela origem `10.12.0.2` (`R02`) no **AS 100**, com `Hold Time` de **15s** e parâmetros padrão (**K1=1, K2=0, K3=1, K4=0, K5=0, K6=0**). Como `R01` teve a interface desligada, apenas `R02` transmite *Hellos* no enlace sem resposta nem troca de *Updates*.
  
Agora vamos ligar a interface **G1** em **R01** com o comando **`no shutdown`**. Vamos observar a captura mantendo o mesmo filtro: **`eigrp`**.

![WIRESHARK](./Imagens/04.png)

- No trecho marcado em vermelho, após o `no shutdown` na `Gi1` do `R01`, o `R01` (`10.12.0.1`) anuncia seu IP via *Gratuitous ARP*, ambos trocam *Hellos* multicast (`224.0.0.10`) e resolvem o MAC via *ARP* (`10.12.0.2` em `50:00:00:02:00:00`), formando a adjacência. Em seguida, surgem *Updates* (com *INIT* / rotas anunciadas) e *Hello (Ack)* em unicast entre `10.12.0.1` e `10.12.0.2` para sincronizar a topologia, passando depois aos *Hellos* periódicos de ~5s.

Agora vamos analisar os pacotes. Vamos expandir um pacote **UPDATE**.

![WIRESHARK](./Imagens/05.png)

Na captura do pacote **313** (`10.12.0.1` -> `224.0.0.10`), o filtro `eigrp` está ativo em minúsculas (válido) e exibe a troca de mensagens EIGRP após a subida da interface:

- **Cabeçalho EIGRP:** `Version: 2`, `Opcode: Update (1)`, `Autonomous System: 100`, `Sequence: 5` e `Acknowledge: 0`, com a flag **End Of Table** marcada (`1... = End Of Table: Set`) e `Init` desligado (`0`), indicando o encerramento da troca inicial de tabela daquele ciclo de atualização.
- **Anúncio de rota interna (`Internal Route`):** o roteador `R01` (`RouterID: 1.1.1.1`) anuncia o prefixo **`1.1.1.1/32`** (`Prefix Length: 32`, `Destination: 1.1.1.1`) em IPv4 (`AFI: IPv4 (1)`) utilizando **Wide Metric**, com `NextHop: 0.0.0.0` (indicando que a rota é originada/anunciada localmente no emissor para o segmento).
- **Sequência na lista superior:** logo após os *Updates* (pacotes **309** a **321**) e os respectivos *Hello (Ack)* em unicast (`10.12.0.1` <-> `10.12.0.2`), a partir do pacote **323** o enlace estabiliza apenas com *Hellos* periódicos para `224.0.0.10`.

![WIRESHARK](./Imagens/06.png)

- Na captura do pacote **316** (`10.12.0.2` -> `10.12.0.1`, `Opcode: Update (1)`), o **R02** (`RouterID: 2.2.2.2`) anuncia o prefixo **2.2.2.2/32** em IPv4 (`AFI: IPv4 (1)`) com **Wide Metric** (`NextHop: 0.0.0.0`) e flag **End Of Table** ativa no **AS 100**. No mesmo cabeçalho, o pacote exibe `Sequence: 5` e `Acknowledge: 5` (confirmação embutida na troca confiável), enquanto a confirmação explícita em *Hello (Ack)* (`Acknowledge: 5`) surge logo a seguir no pacote **317** (`10.12.0.1` -> `10.12.0.2`).

Com isso, concluímos a etapa inicial de construção e validação da topologia no EVE-NG e estabelecemos o nosso **baseline operacional** — tanto na CLI (adjacência ativa, *Router-IDs* fixados e prefixos trocados) quanto no Wireshark (*Hellos* periódicos, parâmetros `K` padrão, *Updates* e *Acks* sincronizados). A partir dessa referência íntegra, seguimos agora para os cenários controlados de injeção de falha e troubleshooting prático.

## Lab 04 — Descoberta de Vizinhos: passive-interface e Sub-rede Comum (IPv4)

### 1. Funcionamento Base e Validação Inicial

Com `R01` e `R02` ativos na sub-rede `10.12.0.0/24` e participando do `AS 100`, os pacotes *Hello* circulam via multicast `224.0.0.10` e a adjacência é estabelecida.

Vamos verificar em **R01**

- **`show ip eigrp neighbors`**

```iosx
R01#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.12.0.2               Gi1                      11 00:02:13 1597  5000  0  3
R01#
```

- **`show ip eigrp topology`**

```iosx
R01#show ip eigrp topology
EIGRP-IPv4 VR(AS100) Topology Table for AS(100)/ID(1.1.1.1)
Codes: P - Passive, A - Active, U - Update, Q - Query, R - Reply,
       r - reply Status, s - sia Status

P 2.2.2.2/32, 1 successors, FD is 1392640
        via 10.12.0.2 (1392640/163840), GigabitEthernet1
P 10.12.0.0/30, 1 successors, FD is 1310720
        via Connected, GigabitEthernet1
P 1.1.1.1/32, 1 successors, FD is 163840
        via Connected, Loopback0

R01#
```

### Cenário A

- **Cenário A (`passive-interface`):** Torne `GigabitEthernet1` passiva no `R01` para suprimir o envio e o recebimento de pacotes *Hello* na interface.

### Quebra Controlada (Injeção de Falha)

Vamos entrar em **R01** e bloquear os pacotes **Hello** na interface **`G1`**.

```iosx
R01#conf t
R01(config)#router eigrp AS100
R01(config-router)#address-family ipv4 unicast autonomous-system 100
R01(config-router-af)#af-interface g1
R01(config-router-af-interface)#passive-interface
R01(config-router-af-interface)#
```

Ao aplicarmos o comando **`passive-interface`** na interface **g1** ja recebemos um log direto no terminal.

```iosx
*Dec  3 08:35:56.674: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is down: interface passive
```

Isso indica que bloqueamos os pacotes **Hello** na interface e com isso perdemos a vizinhança **Eigrp**.

### Diagnóstico e Correção

No Cenário A, a tabela de vizinhos em `R01` fica vazia e `R02` perde o vizinho após expirar o *Hold Time*. 

Então vamos primeiro verificar a tabela de vizinhança.

```iosx
R01#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
R01#
```

Agora vamos verificar se o Eigrp está respondendo na interface `G1`

```iosx
R01#show ip eigrp interfaces
EIGRP-IPv4 VR(AS100) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Lo0                      0        0/0       0/0           0       0/0            0           0
```

Agora também podemos verificar se encontramos alguma interface no modo passivo.

```iosx
R01#show ip protocols | section Passive
  Passive Interface(s):
     GigabitEthernet1
    GigabitEthernet1
R01#
```

Para corrigirmos o problema, temos que tirar a interface `G1` do modo passivo.

```isox
R01(config)#configure terminal
R01(config)#router eigrp AS100
R01(config-router)#address-family ipv4 unicast autonomous-system 100
R01(config-router-af)#af-interface G1
R01(config-router-af-interface)#no passive-interface
R01(config-router-af-interface)#
```

E logo em seguida recebemos um log no terminal indicando que o Eigrp voltou a formar a vizinhança.

```iosx
*Dec  3 08:54:15.726: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is up: new adjacency
```

Vamos verificar novamente:

```iosx
R01#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.12.0.2               Gi1                      12 00:03:18    4   100  0  6
R01#

R01#show ip eigrp interfaces
EIGRP-IPv4 VR(AS100) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Lo0                      0        0/0       0/0           0       0/0            0           0
Gi1                      1        0/0       0/0           4       0/0           50           0
R01#

R01#show ip protocols | section Passive
R01#
```

### Cenário B

- **Cenário B (Sub-rede divergente):** Altere o endereço IP de `R02` em `GigabitEthernet1` para `10.20.0.2/24`, retirando-o da sub-rede `10.12.0.0/24`.

### Quebra Controlada (Injeção de Falha)

Agora vamos simular que foi digitado um endereço de Ipv4 na interface **`G1`** em **R01**.

```ios
! --- Cenário 4B (alternativa) ---
R02(config)# interface GigabitEthernet1
R02(config-if)# ip address 10.20.0.2 255.255.255.0
```

Logo de cara recebemos o log no terminal.

```iosx
*Dec  3 09:10:13.919: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is down: interface downd
```

### Diagnóstico e Correção

No Cenário B, os pacotes *Hello* chegam na interface, mas o pacote é rejeitado por não pertencer à mesma sub-rede primária (`not on common subnet`).

Porém o log gerado em **R01** pode se mostrar um pouco confuso. Então devemos ir em **R02** e olhar o terminal. Veremos que agora recebemos um outro log.

```iosx
*Dec  3 09:10:13.476: %DUAL-6-NBRINFO: EIGRP-IPv4 100: Neighbor 10.20.0.2 (GigabitEthernet1) is blocked: not on common subnet (10.12.0.2/30)
*Dec  3 09:10:27.195: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.1 (GigabitEthernet1) is down: holding time expired
```

Agora vamos analisar a situação em **R01**.

```iosx
R01#show ip eigrp 100 interfaces
EIGRP-IPv4 VR(AS100) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Lo0                      0        0/0       0/0           0       0/0            0           0
R01#

R01#show ip eigrp 100 neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
R01#
```

Logo, concluímos que o EIGRP não está aplicado a interface **`G1`**, ou seja, ela não foi ativada para o Eigrp. Como solução devemos corrigir o endereço ip na interface.

```iosx
! --- Correção Cenário 4B ---
R01(config)#int g1
R01(config-if)#ip add
R01(config-if)#ip address 10.12.0.1 255.255.255.252
R01(config-if)#end
```

E agora recebemos um log que confirma que obtivemos sucesso.

```iosx
*Dec  3 09:19:51.433: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is up: new adjacency
```

Vamos verificar agora.

```iosx
R01#show ip eigrp 100 interfaces
EIGRP-IPv4 VR(AS100) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Lo0                      0        0/0       0/0           0       0/0            0           0
Gi1                      1        0/0       0/0           2       0/0           50           0

R01#show ip eigrp 100 neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.12.0.2               Gi1                      12 00:01:39    2   100  0  9
R01#
```

Também é interessante olharmos a tabela de roteamento com o comando **`show ip route`**.

```iosx
R01#show ip route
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
C        1.1.1.1 is directly connected, Loopback0
      2.0.0.0/32 is subnetted, 1 subnets
D        2.2.2.2 [90/10880] via 10.12.0.2, 00:02:26, GigabitEthernet1
      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        10.12.0.0/24 is directly connected, GigabitEthernet1
L        10.12.0.1/32 is directly connected, GigabitEthernet1
R01#
```

Analisando a linha:

```iosx
D        2.2.2.2 [90/10880] via 10.12.0.2, 00:02:26, GigabitEthernet1
      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
```

podemos notar que **R01** aprendeu o endereço **2.2.2.2** da loopback de **R02**. Se analisarmos, vemos que temos um **D** marcado no começo da linha o que indica que o endereço foi aprendido via protocolo **EIGRP**

## Lab 05 — Domínio de Roteamento: AS Number Mismatch

Agora vamos simular um erro de AS Number. No EIGRP, um AS mismatch não gera mensagem de log %DUAL-5-NBRCHANGE dizendo "AS mismatch" como acontece em alguns cenários — simplesmente não forma vizinhança (show ip eigrp neighbors continua vazio) enquanto os Hellos no Wireshark continuam chegando com Autonomous System: 10 de um lado e 100 do outro.  
  
### 1. Funcionamento Base e Validação Inicial

Ambos os roteadores operam no `AS 100` e mantêm adjacência ativa na interface `GigabitEthernet1`. Vamos começar verificando em ambos os roteadores.

- **R01**

```iosx
R01#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.12.0.2               Gi1                      12 08:34:49    2   100  0  9
R01#
```

- **R02**

```iosx
R02#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.12.0.1               Gi1                      11 08:35:35    2   100  0  9
R02#
```

Para ler o número do **AS** (`100`), olhe o cabeçalho da saída de `show ip eigrp neighbors` (`EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)`), e não as colunas da tabela como `RTO`. Você também pode confirmar o AS configurado com `show ip protocols` ou `show running-config | section router eigrp`.

### 2. Quebra Controlada (Injeção de Falha)

Para simularmos a falha vamos alterar o número de AS em R01. Agora aqui infelizmente não temos um comando simples para poder alterar isso, temos que apara toda a instância. Então vou deixar as configurações prontas para podermos seguir. Veja primeiro vamos entrar na instância **AS100** em R01 e vamos apagá-la.

```iosx
R01#conf t
R01(config)#router eigrp AS100
R01(config-router)#no address-family ipv4 unicast autonomous-system 100
R01(config-router)#
```

Observe que agora não temos mais nenhuma configuração no nosso Eigrp. O que fica presente é somente a instância nomeada de **AS100**

```iosx
R01#show run | sec eigrp
router eigrp AS100
R01#
```

Então vamos configurá-la com o número de AS 10, simulando um erro de digitação.

```iosx
conf t
router eigrp AS100
address-family ipv4 unicast autonomous-system 10
 af-interface default
  passive-interface
 exit-af-interface
 af-interface GigabitEthernet1
  no passive-interface
 exit-af-interface
 af-interface Loopback0
  no passive-interface
 exit-af-interface
 topology base
 exit-af-topology
 network 1.1.1.1 0.0.0.0
 network 10.12.0.0 0.0.0.3
 eigrp router-id 1.1.1.1
exit-address-family
end
```

### 3. Diagnóstico e Correção

Mesmo com alcance de Camada 2 e Camada 3 intacto e pacotes *Hello* chegando no enlace, a adjacência não se forma porque os processos pertencem a domínios EIGRP distintos (`AS 100` vs. `AS 200`).

Como previsto, no terminal de **R01** não recebemos nenhum tipo de log. Já em **R02** recebemos o seguinte log

```iosx
*Dec  3 18:11:07.085: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.1 (GigabitEthernet1) is down: Interface PEER-TERMINATION received
```

Esse log aconteceu no momento em que alteramos o número de AS e informou somente que perdemos a vizinhança, ou seja, se estivessimos configurando agora do zero o EIGRP, não teriamos nenhum tipo de aviso em tela informando que os roteadores **não são vizinhos.** Vamos confirmar isso nos dois roteadores.

```iosx
R01#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(10)
R01#

R02#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
R02#
```

Agora vamos ligar o wireshark na interface **`G1`** em ambos os roteadores e vamos utilizar os filtros da seguinte maneira.

**R01**  
  
- **`ip.src == 10.12.0.1`**

![WIRESHARK](./Imagens/07.png)

**R02**  

- **`ip.src == 10.12.0.1`**

![WIRESHARK](./Imagens/08.png)

Com isso conseguimos comprovar que os números de AS estão diferente e portanto a vizinhança não forma.

**Correção**  

Para podermos corrigir o problema, é o mesmo processo que utlizamos para alterar o número do AS. Então vamos em R01 e voltar o AS para 100.

```iosx
conf t
router eigrp AS100
no address-family ipv4 unicast autonomous-system 10
!
! Apagamos a instancia as 10
!
! configurando a instancia as 100
!
address-family ipv4 unicast autonomous-system 100
 af-interface default
  passive-interface
 exit-af-interface
 af-interface GigabitEthernet1
  no passive-interface
 exit-af-interface
 af-interface Loopback0
  no passive-interface
 exit-af-interface
 topology base
 exit-af-topology
 network 1.1.1.1 0.0.0.0
 network 10.12.0.0 0.0.0.3
 eigrp router-id 1.1.1.1
exit-address-family
end
```

## Lab 06 — Coeficientes de Métrica: K-Values Mismatch

### 1. Funcionamento Base e Validação Inicial

Em estado padrão, `R01` e `R02` operam com `K1=1, K2=0, K3=1, K4=0, K5=0` e adjacência estabelecida.

```text
R01#show ip protocols | include Metric weight
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0 K6=0
R01#
```

### 2. Quebra Controlada (Injeção de Falha)

Altere os pesos de métrica apenas em `R01`, ativando `K2` (`Load`).

```text
R01(config)#router eigrp AS100
R01(config-router)#address-family ipv4 unicast autonomous-system 100
R01(config-router-af)#metric weights 0 1 1 1 0 0
R01(config-router-af)#
```

### 3. Diagnóstico e Correção

A divergência nos `K-Values` anunciados nos pacotes *Hello* derruba imediatamente a adjacência e registra `K-value mismatch` no console.

```iosx
! --- Sintoma no console ---
*Dec  3 21:44:41.489: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is down: metric changed
*Dec  3 21:44:45.671: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is down: K-value mismatch
```

> Para que esse problema não tivesse ocorrido, teríamos que ter executado o mesmo comando **`etric weights 0 1 1 1 0 0`** em **R02**. Perceba que somente ao executar o comando em R01, automaticamente recebemos as mensagens e a vizinhança cai imdeiatamente. Por isso que as boas práticas dizem para executar esse tipo de alteração em ambientes controlado, com janelas de manutenção agendadadas e bem documentadas. **Isso pode parar a rede em produção. Cuidado.**

```iosx
R01(config-router-af)#do sho ip eigrp neig
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
R01(config-router-af)#
```

**Correção**  

Para voltarmos ao nosso ambiente em estado correto e funcional, basta desfazer o comando anterioro ou executar o mesmo comando em R02 para os dois roteadores ficarem iguais. Aqui vou desfazer o comando.

```iosx
! --- Correção (restaurar simetria dos K-values) ---
R01(config)# router eigrp 100
R01(config-router)# no metric weights
```

Automaticamente recebemos o log de nova adjacÊncia formada:

```iosx
*Dec  3 21:52:55.412: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is up: new adjacency

R01(config-router-af)#do sho ip eigrp neig
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.12.0.2               Gi1                      12 00:00:56    4   100  0  6
R01(config-router-af)#
```

![METRIC](./Imagens/09.png)

## Lab 07 — Segurança no Enlace: Autenticação Divergente

Aqui partimos de uma adjacência EIGRP já estável entre R01 e R02 na GigabitEthernet1 para testar como o protocolo se comporta quando ativamos autenticação MD5 com chaves divergentes — observando na prática o bloqueio da vizinhança e como alinhar as key-string restaura a troca de rotas com segurança.

### 1. Funcionamento Base e Validação Inicial

Adjacência ativa entre `R01` e `R02` na interface `GigabitEthernet1` antes da aplicação da política de autenticação.

```iosx
R01#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.12.0.2               Gi1                      12 00:00:33    4   100  0  3
R01#
```

### 2. Quebra Controlada (Injeção de Falha)

Configure autenticação `md5` no `AS 100` em ambos os roteadores utilizando o **EIGRP Named Mode** (`af-interface GigabitEthernet1`), aplicando uma `key-string` diferente no `R02`.

- **R01**

```iosx
! --- R01 (Named Mode) ---
R01(config)# key chain EIGRP_CHAIN
R01(config-keychain)# key 1
R01(config-keychain-key)# key-string ChaveSeguraR01
R01(config-keychain-key)# exit
R01(config-keychain)# exit
R01(config)# router eigrp AS100
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# af-interface GigabitEthernet1
R01(config-router-af-interface)# authentication mode md5
R01(config-router-af-interface)# authentication key-chain EIGRP_CHAIN
R01(config-router-af-interface)# exit-af-interface
R01(config-router-af)# exit-address-family
R01(config-router)# exit
```

Ao configurarmos a autenticação, já recebemos um log indicando que perdemos a adjacência entre os roteadores.

```iosx
*Dec  4 02:36:23.935: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is down: authentication mode changed
```

E, em **R02** recebemos o log indicando o erro de autentocação.

```iosx
*Dec  4 02:37:16.128: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.1 (GigabitEthernet1) is down: Auth failure
```

- **R02**

Vamos configurar a autenticação em **R02** mas com uma chave diferente para simular o erro de autenticação.

```iosx
! --- R02 (Named Mode - chave divergente) ---
R02(config)# key chain EIGRP_CHAIN
R02(config-keychain)# key 1
R02(config-keychain-key)# key-string ChaveDiferenteR02
R02(config-keychain-key)# exit
R02(config-keychain)# exit
R02(config)# router eigrp AS100
R02(config-router)# address-family ipv4 unicast autonomous-system 100
R02(config-router-af)# af-interface GigabitEthernet1
R02(config-router-af-interface)# authentication mode md5
R02(config-router-af-interface)# authentication key-chain EIGRP_CHAIN
R02(config-router-af-interface)# exit-af-interface
R02(config-router-af)# exit-address-family
R02(config-router)# exit
```

### 3. Diagnóstico e Correção

A incompatibilidade criptográfica impede a validação dos pacotes EIGRP e derruba ou bloqueia a adjacência no enlace.

Agora vamos faer algumas verificações. Então vamos começar analisando os logs. Então vamos executar os comando em **R01**

```iosx
R01#show logging | include DUAL|EIGRP
*Dec  4 02:26:40.865: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is up: new adjacency
*Dec  4 02:36:23.935: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.2 (GigabitEthernet1) is down: authentication mode changed
R01#
```

Agora vamos analisar a tabela de vizinhança.

```iosx
R01#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
R01#
```

Agora vamos utilzar comandos **debug**. É necessário alertar que os comandos debug deve ser usado com cuidado e sempre que precisar desativar, vamos utilizar o comando **undebug all**

```iosx
R01#debug eigrp packets
    (UPDATE, REQUEST, QUERY, REPLY, HELLO, UNKNOWN, PROBE, ACK, STUB, SIAQUERY, SIAREPLY)
EIGRP Packet debugging is on
R01#
*Dec  4 02:56:35.847: EIGRP: Sending HELLO on Gi1 - paklen 60
*Dec  4 02:56:35.847:   AS 100, Flags 0x0:(NULL), Seq 0/0 interfaceQ 0/0 iidbQ un/rely 0/0
*Dec  4 02:56:39.428: EIGRP: pkt key id = 1, authentication mismatch
*Dec  4 02:56:39.428: EIGRP: Gi1: ignored packet from 10.12.0.2, opcode = 5 (invalid authentication)
*Dec  4 02:56:40.352: EIGRP: Sending HELLO on Gi1 - paklen 60
```

Agora vamos corrigir o problema. Temos que ajustar a senha em **R02**. Temos que trocar a senha para **ChaveSeguraR01**.

```iosx
configure terminal
key chain EIGRP_CHAIN
 key 1
  key-string ChaveSeguraR01
 exit
exit
end
```

Ao ajustarmos a senha, recebemos de cara logs no terminal indicando que a autenticação funcionaou.

```iosx
*Dec  4 03:15:47.687: %DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.12.0.1 (GigabitEthernet1) is up: new adjacency
*Dec  4 03:15:48.256: %SYS-5-CONFIG_I: Configured from console by console
```

Agora vamos verificar a tabela de vizinhaça em **R02** mesmo.

```iosx
R02#show ip eigrp neighbors
EIGRP-IPv4 VR(AS100) Address-Family Neighbors for AS(100)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
0   10.12.0.1               Gi1                      14 00:01:29    2   100  0  6
R02#
```

Também podemos exibir a chave de autenticação.

```iosx
R02#show key chain EIGRP_CHAIN
Key-chain EIGRP_CHAIN:
    key 1 -- text "ChaveSeguraR01"
        accept lifetime (always valid) - (always valid) [valid now]
        send lifetime (always valid) - (always valid) [valid now]
R02#
```

---CONTINUAR DAQUI---

## Lab 08 — Comportamento em Prova e Produção: Timers Assimétricos

### 1. Funcionamento Base e Validação Inicial

`R01` e `R02` operam com *Hello Timer* padrão de `5s` e *Hold Time* de `15s` na interface `GigabitEthernet1`.

### 2. Quebra Controlada (Ajuste Assimétrico de Timers)

Altere os temporizadores apenas no `R01` para `hello-interval 10` e `hold-time 30`, mantendo `5s / 15s` no `R02`.

```text
R01(config)# router eigrp AS100
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# af-interface GigabitEthernet1
R01(config-router-af-interface)# hello-interval 10
R01(config-router-af-interface)# hold-time 30
R01(config-router-af-interface)# exit-af-interface
R01(config-router-af)# exit-address-family
R01(config-router)# exit
```

### 3. Diagnóstico e Ajuste Seguro

A adjacência permanece estável porque o EIGRP não exige igualdade de timers entre vizinhos: `R02` aplica o *Hold Time* de `30s` anunciado pelo `R01`, e `R01` mantém `15s` para monitorar o `R02`. A falha ocorreria apenas se algum lado configurasse *Hold Time* inferior ao *Hello Interval* do vizinho, gerando *flapping*.
  
Agora vamos analisar nos dois roteadores para vermos como estão as configurações.

- **R01**

```iosx
R01#show ip eigrp interfaces detail GigabitEthernet1
EIGRP-IPv4 VR(AS100) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      1        0/0       0/0           3       0/0           50           0
  Hello-interval is 10, Hold-time is 30
  Split-horizon is enabled
  Next xmit serial <none>
  Packetized sent/expedited: 4/0
  Hello's sent/expedited: 892/3
  Un/reliable mcasts: 0/4  Un/reliable ucasts: 4/3
  Mcast exceptions: 0  CR packets: 0  ACKs suppressed: 0
  Retransmissions sent: 1  Out-of-sequence rcvd: 0
  Topology-ids on interface - 0
  Authentication mode is md5,  key-chain is "EIGRP_CHAIN"
  Topologies advertised on this interface:  base
  Topologies not advertised on this interface:

R01#
```

- **R02**

```iosx
R02#show ip eigrp interfaces detail GigabitEthernet1
EIGRP-IPv4 VR(AS100) Address-Family Interfaces for AS(100)
                              Xmit Queue   PeerQ        Mean   Pacing Time   Multicast    Pending
Interface              Peers  Un/Reliable  Un/Reliable  SRTT   Un/Reliable   Flow Timer   Routes
Gi1                      1        0/0       0/0           2       0/0           50           0
  Hello-interval is 5, Hold-time is 15
  Split-horizon is enabled
  Next xmit serial <none>
  Packetized sent/expedited: 5/2
  Hello's sent/expedited: 952/4
  Un/reliable mcasts: 0/4  Un/reliable ucasts: 6/15
  Mcast exceptions: 0  CR packets: 0  ACKs suppressed: 0
  Retransmissions sent: 12  Out-of-sequence rcvd: 0
  Topology-ids on interface - 0
  Authentication mode is md5,  key-chain is "EIGRP_CHAIN"
  Topologies advertised on this interface:  base
  Topologies not advertised on this interface:

R02#
```

Com isso, podemos observar que os valores de **Hello-interval e Hold-time** estão difrentes. Aqui a adjacência não cai, mas pode deixar o cenário instável.

## Matriz Consolidada de Troubleshooting e Comandos de Verificação

| Cenário / Condição                                     | Bloqueia Adjacência? | Comando de Diagnóstico Principal                              | Ação Corretiva                                    |
| :---                                                   | :---:                | :---                                                          | :---                                              |
| `passive-interface` ativa no enlace                    | **Sim**              | `show ip protocols` / `show ip eigrp neighbors`               | Remover `passive-interface` no enlace             |
| Sub-rede primária diferente (IPv4)                     | **Sim**              | `show ip interface brief` / `show ip eigrp neighbors`         | Alinhar IP e máscara na mesma sub-rede            |
| `AS Number` diferente                                  | **Sim**              | `show ip protocols` / `show ip eigrp neighbors`               | Configurar o mesmo `AS` nos vizinhos              |
| `K-Values` divergentes                                 | **Sim**              | `show ip protocols` / logs `%DUAL-5-NBRCHANGE`                | Igualar `metric weights` / `no metric weights`    |
| Autenticação divergente                                | **Sim**              | `show key chain` / `debug eigrp packets`                      | Sincronizar modo, `key ID` e `key-string`         |
| `Hello` / `Hold` assimétricos (`Hold >= Hello` do par) | **Não**              | `show ip eigrp interfaces detail` / `show ip eigrp neighbors` | Evitar `Hold Time` menor que o `Hello` do vizinho |

## 🧪 Próximos Passos

Avançar para a teoria de **Prevenção e Tratamento de Loops no EIGRP** (*Split Horizon*, *Poison Reverse*, *Feasibility Condition*, comportamento de *Queries/SIA* e prevenção de loops em rotas externas) e, na sequência, expandir a topologia no **EVE-NG** com múltiplos roteadores para validar caminhos redundantes e convergência em bancada.