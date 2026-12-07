# Layer 3 Infrastructure: EIGRP (Parte 08) — Métrica Composta, Wide Metrics, ECMP, UCMP (Variance) e Filtragem de Rotas

- [Layer 3 Infrastructure: EIGRP (Parte 08) — Métrica Composta, Wide Metrics, ECMP, UCMP (Variance) e Filtragem de Rotas](#layer-3-infrastructure-eigrp-parte-08--métrica-composta-wide-metrics-ecmp-ucmp-variance-e-filtragem-de-rotas)
  - [🎯 Objetivo e Contexto na Trilha CCNP ENCOR (350-401)](#-objetivo-e-contexto-na-trilha-ccnp-encor-350-401)
  - [Como Este Documento Deve Ser Lido](#como-este-documento-deve-ser-lido)
  - [1. Anatomia da Métrica no EIGRP: Clássica vs. Wide Metrics](#1-anatomia-da-métrica-no-eigrp-clássica-vs-wide-metrics)
    - [Componentes Vetoriais e Regra de Agregação no Caminho](#componentes-vetoriais-e-regra-de-agregação-no-caminho)
    - [Fórmula Clássica (32 bits) e Limitação de Escalabilidade](#fórmula-clássica-32-bits-e-limitação-de-escalabilidade)
    - [Wide Metrics (64 bits) no EIGRP Named Mode e Escala para RIB](#wide-metrics-64-bits-no-eigrp-named-mode-e-escala-para-rib)
  - [2. Manipulação Controlada de Métrica: Delay, Bandwidth e Offset-List](#2-manipulação-controlada-de-métrica-delay-bandwidth-e-offset-list)
    - [Por Que Preferir `delay` em Vez de `bandwidth`](#por-que-preferir-delay-em-vez-de-bandwidth)
    - [Ajuste Direcional com `offset-list`](#ajuste-direcional-com-offset-list)
  - [3. Balanceamento de Carga Igual (ECMP) e Desigual (UCMP com `variance`)](#3-balanceamento-de-carga-igual-ecmp-e-desigual-ucmp-com-variance)
    - [Balanceamento de Carga Igual (ECMP) e `maximum-paths`](#balanceamento-de-carga-igual-ecmp-e-maximum-paths)
    - [Balanceamento de Carga Desigual (UCMP) e a Regra do Multiplicador `variance`](#balanceamento-de-carga-desigual-ucmp-e-a-regra-do-multiplicador-variance)
    - [Proporção de Tráfego (`traffic share count`) e Modos de Distribuição](#proporção-de-tráfego-traffic-share-count-e-modos-de-distribuição)
  - [4. Filtragem de Rotas no EIGRP Named Mode](#4-filtragem-de-rotas-no-eigrp-named-mode)
    - [Controle de Atualizações com `distribute-list` (ACL e Prefix-List)](#controle-de-atualizações-com-distribute-list-acl-e-prefix-list)
    - [Diferença Operacional Entre Filtragem de Entrada (`in`) e Saída (`out`)](#diferença-operacional-entre-filtragem-de-entrada-in-e-saída-out)
  - [5. Escopo de Domínio: Autonomous System Único vs. Áreas Hierárquicas](#5-escopo-de-domínio-autonomous-system-único-vs-áreas-hierárquicas)
  - [6. Resumo para Revisão e Próximos Passos](#6-resumo-para-revisão-e-próximos-passos)
  - [🧪 Pronto para Testar seu Conhecimento?](#-pronto-para-testar-seu-conhecimento)
  - [🧪 Próximos Passos](#-próximos-passos)

## 🎯 Objetivo e Contexto na Trilha CCNP ENCOR (350-401)

Este documento aprofunda a engenharia de seleção de caminhos, o cálculo matemático de métricas e o controle de tráfego no **EIGRP** voltados ao exame **CCNP ENCOR 350-401** (tópico **3.2.a**), conectando a formulação matemática de **Wide Metrics** à execução determinística de balanceamento de carga igual (**ECMP**), balanceamento de carga desigual (**UCMP**) e filtragem de prefixos em **EIGRP Named Mode**.

Ao dominar como o algoritmo **DUAL** pondera largura de banda e atraso, aplica o multiplicador `variance` sob a restrição da *Feasibility Condition* e restringe anúncios por fronteira de interface, o profissional adquire previsibilidade total sobre o fluxo de pacotes em topologias redundantes antes de validar esses comportamentos na bancada de quatro roteadores no **EVE-NG**.

## Como Este Documento Deve Ser Lido

A estrutura segue uma progressão direta da fórmula de cálculo até o controle fino da tabela de roteamento:

1. **Cálculo de Métrica:** Compreenda a transição da métrica clássica de 32 bits para as *Wide Metrics* de 64 bits utilizadas por padrão no *Named Mode*.
2. **Engenharia de Tráfego:** Entenda por que o ajuste de `delay` supera a alteração de `bandwidth` e como o `offset-list` atua em pontos específicos do caminho.
3. **ECMP e UCMP (`variance`):** Domine as duas condições obrigatórias para que um caminho de custo maior entre na *RIB* sem risco de loop.
4. **Filtragem de Prefixos:** Veja como aplicar `distribute-list` com *Prefix-Lists* dentro do contexto `topology base` no *Named Mode*.

## 1. Anatomia da Métrica no EIGRP: Clássica vs. Wide Metrics

### Componentes Vetoriais e Regra de Agregação no Caminho

Diferente de protocolos *Link-State* que somam um custo escalar único por enlace, o EIGRP transporta um **vetor de métricas** ao longo do percurso, tratando cada atributo de maneira distinta entre a origem e o destino:

* **Minimum Bandwidth ($\text{BW}_{\min}$):** Identifica o **menor valor de largura de banda** (em $\text{Kbps}$) encontrado entre todas as interfaces de saída ao longo do caminho até o destino (o gargalo do percurso).
* **Cumulative Delay ($\text{Delay}_{\text{total}}$):** Soma os **atrasos acumulados** de todas as interfaces de saída ao longo do caminho até o destino.
* **Reliability e Load:** Valores dinâmicos medidos de `1` a `255` (desabilitados por padrão porque $K_2 = 0$ e $K_4 = 0$).

```mermaid
flowchart LR
    ORIG["Origem (R01)"] -- "Link 1<br/>BW: 10 Gbps | Delay: 10 μs" --> HOP1["Salto Intermediário (R02)"]
    HOP1 -- "Link 2 (Gargalo)<br/>BW: 1 Gbps | Delay: 10 μs" --> HOP2["Salto Final (R04)"]
    HOP2 -- "Loopback Destino<br/>BW: 8 Gbps | Delay: 5000 μs" --> DEST(("10.44.1.0/24"))

    CALC["Agregação Vetorial no Caminho:<br/>• BW_min = min(10G, 1G, 8G) = 1 Gbps<br/>• Delay_total = 10 + 10 + 5000 = 5020 μs"]

    HOP2 -.-> CALC

    style CALC fill:#cce5ff,color:#004085,stroke:#b8daff
```

### Fórmula Clássica (32 bits) e Limitação de Escalabilidade

Com os pesos padrão ($K_1 = 1, K_2 = 0, K_3 = 1, K_4 = 0, K_5 = 0$), a métrica clássica do EIGRP é calculada em unidades de **dezenas de microssegundos** para o atraso e referenciada a $10^7\text{ Kbps}$ ($10\text{ Gbps}$) para a largura de banda:

$$\text{Métrica}_{\text{Clássica}} = 256 \times \left( \frac{10^7}{\text{BW}_{\min\text{ (Kbps)}}} + \sum \frac{\text{Delay}_{\text{ (}\mu\text{s)}}}{10} \right)$$

**Problema operacional em redes modernas:** Como a divisão inteira $\left\lfloor \frac{10^7}{\text{BW}_{\min}} \right\rfloor$ retorna `1` para qualquer enlace igual ou superior a $10\text{ Gbps}$ ($10\text{G}$, $40\text{G}$ ou $100\text{G}$), a métrica clássica perde granularidade em enlaces de alta velocidade e satura o campo de 32 bits em caminhos longos.

### Wide Metrics (64 bits) no EIGRP Named Mode e Escala para RIB

Para suportar enlaces de até $4{,}2\text{ Tbps}$ sem perda de precisão, o **EIGRP Named Mode** adota nativamente as **Wide Metrics** (64 bits), elevando o fator de escala para $65536$ e expressando o atraso em **picossegundos** ($1\ \mu\text{s} = 10^6\text{ ps}$):

$$\text{Wide Metric} = \left( \frac{10^7 \times 65536}{\text{BW}_{\min\text{ (Kbps)}}} \right) + \left( \frac{\sum \text{Delay}_{\text{ (ps)}} \times 65536}{10^6} \right)$$

Como a tabela de roteamento IPv4 (*RIB*) do Cisco IOS / IOS-XE armazena métricas em campos de **32 bits**, o roteador divide a *Wide Metric* pelo fator **`metric rib-scale`** (padrão **`128`**) antes de instalar a rota na *RIB*:

$$\text{Métrica}_{\text{RIB}} = \frac{\text{Wide Metric}}{128}$$

```mermaid
flowchart LR
    A["Atributos da Interface<br/>BW (Kbps) e Delay (ps)"] --> B["Motor DUAL (Named Mode)<br/>Cálculo Wide Metric (64 bits)<br/>Fator de Escala: 65536"]
    B --> C["Topology Table<br/>Exibe Wide Metric Bruta<br/>Ex.: 2.048.000"]
    C --> D["Conversão RIB-Scale<br/>Divisão por 128<br/>(metric rib-scale)"]
    D --> E["Tabela de Roteamento (RIB)<br/>Instala Métrica 32 bits<br/>Ex.: [90/16000]"]

    style C fill:#fff3cd,color:#856404,stroke:#ffeeba
    style E fill:#d4edda,color:#155724,stroke:#c3e6cb
```

> 💡 **Leitura na prática:** Na saída de `show ip eigrp topology` em *Named Mode*, o valor composto exibido (ex.: `2048000`) corresponde à *Wide Metric*, enquanto `show ip route` exibe o valor escalonado para 32 bits (ex.: `2048000 / 128 = 16000`).

![WIDE_METRICS](./Imagens/01.png)

## 2. Manipulação Controlada de Métrica: Delay, Bandwidth e Offset-List

### Por Que Preferir `delay` em Vez de `bandwidth`

Embora ambos os parâmetros integrem a fórmula padrão ($K_1 = 1$ e $K_3 = 1$), a alteração de **`delay`** na interface é a boa prática recomendada em engenharia de tráfego EIGRP:

| Critério Operacional         | Alterar `delay <dezenas_de_us>`                  | Alterar `bandwidth <kbps>`                                                           |
| :---                         | :---                                             | :---                                                                                 |
| **Impacto no cálculo EIGRP** | Soma diretamente ao atraso acumulado do percurso | Afeta o caminho apenas se tornar-se o menor $\text{BW}_{\min}$ da rota               |
| **Efeitos colaterais**       | Nenhum efeito fora do cálculo de métrica EIGRP   | Altera políticas de **QoS** (porcentagens de banda), **NetFlow** e estatísticas SNMP |
| **Previsibilidade**          | Determinística em qualquer enlace da topologia   | Pode ser mascarada por um gargalo menor em outro salto                               |

```iosx
! --- Ajuste granular de Delay na interface (unidade: dezenas de microssegundos) ---
R01(config)# interface GigabitEthernet2
R01(config-if)# delay 100
R01(config-if)# exit
```

### Ajuste Direcional com `offset-list`

O comando **`offset-list`** adiciona um incremento inteiro positivo diretamente à métrica composta de rotas aprendidas (`in`) ou anunciadas (`out`) em uma interface específica, permitindo influenciar prefixos seletivos sem alterar o *delay* físico do enlace para todo o tráfego.

No **EIGRP Named Mode**, o `offset-list` é configurado dentro do contexto **`topology base`**:

```iosx
! --- Cria ACL identificando o prefixo alvo ---
R01(config)# ip access-list standard ACL_PREF_10_44
R01(config-std-nacl)# permit 10.44.1.0 0.0.0.255
R01(config-std-nacl)# exit

! --- Aplica incremento de métrica na entrada da GigabitEthernet2 ---
R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# topology base
R01(config-router-af-topology)# offset-list ACL_PREF_10_44 in 500000 GigabitEthernet2
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

## 3. Balanceamento de Carga Igual (ECMP) e Desigual (UCMP com `variance`)

### Balanceamento de Carga Igual (ECMP) e `maximum-paths`

Por padrão, quando dois ou mais caminhos até o mesmo destino possuem **exatamente a mesma Feasible Distance ($\text{FD}$)**, o EIGRP os instala simultaneamente na *RIB* como **Successors**, distribuindo o tráfego igualmente entre eles (**ECMP** — *Equal-Cost Multipath*).

* **Limite padrão no IOS / IOS-XE:** Até **4 caminhos** de custo igual (`maximum-paths 4`).
* **Expansão:** Pode ser ajustado até `32` caminhos dentro de `topology base` (`maximum-paths <1-32>`), ou reduzido para `maximum-paths 1` quando se deseja desabilitar o balanceamento.

### Balanceamento de Carga Desigual (UCMP) e a Regra do Multiplicador `variance`

O EIGRP é o único protocolo IGP padrão capaz de realizar **balanceamento de carga desigual (UCMP — *Unequal-Cost Multipath*)** nativamente, utilizando o comando **`variance <1-128>`** (valor padrão igual a `1`, que restringe o balanceamento apenas a custos iguais).

Para que um caminho alternativo de métrica maior seja instalado na *RIB* junto com o *Successor*, ele precisa atender simultaneamente a **duas condições obrigatórias**:

1. **Ser um *Feasible Successor* válido (Garantia anti-loop):**
   $$\text{RD}_{\text{alternativo}} < \text{FD}_{\text{local}}$$

2. **Ter métrica total inferior ao produto da menor $\text{FD}$ pelo multiplicador `variance`:**
   $$\text{Métrica}_{\text{alternativo}} < \text{FD}_{\text{local}} \times \text{variance}$$

> ⚠️ **Pegadinha clássica de exame e operação:** Se um caminho tiver métrica dentro do limite $\text{FD} \times \text{variance}$, mas **não** atender à *Feasibility Condition* ($\text{RD} \ge \text{FD}$), ele será **rejeitado** do balanceamento desigual. O DUAL nunca sacrifica a garantia matemática contra loops em troca de balanceamento de carga.

```mermaid
flowchart TD
    A["Caminho Alternativo na Topology Table"] --> B{"Atende Feasibility Condition?<br/>RD < FD"}
    B -- Não --> C["Rejeitado: Risco de Loop<br/>Permanece apenas em all-links"]
    B -- Sim --> D{"Métrica Total < FD × variance?"}
    D -- Não --> E["Mantido apenas como<br/>Feasible Successor de Backup"]
    D -- Sim --> F["Instalado na RIB para<br/>Balanceamento Desigual (UCMP)"]

    style C fill:#f8d7da,color:#721c24,stroke:#f5c6cb
    style E fill:#fff3cd,color:#856404,stroke:#ffeeba
    style F fill:#d4edda,color:#155724,stroke:#c3e6cb
```

### Proporção de Tráfego (`traffic share count`) e Modos de Distribuição

Quando múltiplos caminhos entram na *RIB* via `variance`, o EIGRP calcula o **`traffic share count`** (exibido em `show ip route <prefixo>`) de forma inversamente proporcional à métrica de cada rota:

* **Exemplo prático:** Se o caminho primário possui métrica `2000` e o secundário possui métrica `4000` (com `variance 3`), o roteador atribui `traffic share count` de **`2` pacotes/fluxos** para o caminho primário para cada **`1` pacote/fluxo** enviado pelo caminho secundário.
* **Controle de modo (`traffic-share`):**
  * `traffic-share balanced` *(padrão)*: Distribui o tráfego proporcionalmente à razão inversa das métricas.
  * `traffic-share min across-interfaces`: Instala os caminhos na *RIB* para convergência rápida, mas encaminha tráfego ativo apenas pelo caminho de menor métrica.

```mermaid
flowchart LR
    R01["R01 (Origem)<br/>variance 3<br/>traffic-share balanced"]
    R02["Caminho A (Successor)<br/>Métrica: 2.000<br/>Traffic Share: 2"]
    R03["Caminho B (Feasible Successor)<br/>Métrica: 4.000 (RD < 2.000)<br/>Traffic Share: 1"]
    DEST(("Destino<br/>10.44.1.0/24"))

    R01 -- "2/3 do Tráfego (66,7%)" --> R02
    R01 -- "1/3 do Tráfego (33,3%)" --> R03
    R02 --> DEST
    R03 --> DEST

    style R02 fill:#d4edda,color:#155724,stroke:#c3e6cb
    style R03 fill:#cce5ff,color:#004085,stroke:#b8daff
```

```iosx
! --- Configuração de UCMP (variance) no EIGRP Named Mode ---
R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# topology base
R01(config-router-af-topology)# variance 2
R01(config-router-af-topology)# traffic-share balanced
R01(config-router-af-topology)# maximum-paths 4
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

![DECISÂO_UCMP](./Imagens/02.png)

## 4. Filtragem de Rotas no EIGRP Named Mode

### Controle de Atualizações com `distribute-list` (ACL e Prefix-List)

Por operar como protocolo *Distance Vector* avançado, cada roteador EIGRP decide quais rotas aceita em sua *Topology Table* e quais anúncios propaga aos vizinhos. A filtragem de prefixos é realizada por meio de **`distribute-list`** referenciando uma **IP Prefix-List** (preferencial pela precisão de máscara) ou uma **Access Control List (ACL)** dentro de **`topology base`**.

```iosx
! --- 1. Define a Prefix-List negando 10.44.3.0/24 e liberando o restante ---
R01(config)# ip prefix-list PL_FILTRO_ENTRADA seq 10 deny 10.44.3.0/24
R01(config)# ip prefix-list PL_FILTRO_ENTRADA seq 20 permit 0.0.0.0/0 le 32

! --- 2. Aplica o filtro na entrada da interface GigabitEthernet2 ---
R01(config)# router eigrp ENCOR_LAB
R01(config-router)# address-family ipv4 unicast autonomous-system 100
R01(config-router-af)# topology base
R01(config-router-af-topology)# distribute-list prefix PL_FILTRO_ENTRADA in GigabitEthernet2
R01(config-router-af-topology)# exit-af-topology
R01(config-router-af)# exit-address-family
```

### Diferença Operacional Entre Filtragem de Entrada (`in`) e Saída (`out`)

```mermaid
flowchart LR
    subgraph R03_BOX ["Vizinho Emissor (R03)"]
        U_IN["Update EIGRP Recebido<br/>10.44.1.0/24, 10.44.2.0/24, 10.44.3.0/24"]
    end

    subgraph R01_BOX ["Roteador Local (R01)"]
        F_IN{"distribute-list IN<br/>(Interface Gi2)"}
        TOP["EIGRP Topology Table & RIB Local"]
        F_OUT{"distribute-list OUT<br/>(Interface Gi1)"}
    end

    subgraph R02_BOX ["Vizinho Receptor (R02)"]
        U_OUT["Update EIGRP Propagado"]
    end

    U_IN --> F_IN
    F_IN -- "Prefixos Permitidos" --> TOP
    F_IN -. "Prefixo Negado<br/>(Descartado antes</br> da Topology)" .-> DROP1((X))
    TOP --> F_OUT
    F_OUT -- "Prefixos Permitidos" --> U_OUT
    F_OUT -. "Prefixo Negado<br/>(Mantido na RIB local,</br> não anunciado)" .-> DROP2((X))

    style DROP1 fill:#f8d7da,color:#721c24,stroke:#f5c6cb
    style DROP2 fill:#fff3cd,color:#856404,stroke:#ffeeba
```

* **Filtragem na entrada (`in`):** Impede que o prefixo recebido de um vizinho seja inserido na *Topology Table* local (e, consequentemente, na *RIB* e nos repasses futuros daquele roteador).
* **Filtragem na saída (`out`):** Permite que o roteador local utilize a rota normalmente em sua própria *RIB*, mas bloqueia o anúncio desse prefixo para os vizinhos conectados à interface filtrada.
* **Impacto na adjacência:** A aplicação de `distribute-list` provoca o envio de atualizações de resincronização sem derrubar a vizinhança EIGRP.

## 5. Escopo de Domínio: Autonomous System Único vs. Áreas Hierárquicas

Um ponto central na comparação arquitetural do tópico **3.2.a** é como cada protocolo delimita fronteiras de topologia e contenção de atualizações:

```mermaid
flowchart TB
    subgraph EIGRP_DOM ["EIGRP: Domínio Plano (Autonomous System 100)"]
        direction LR
        E1["R01"] --- E2["R02<br/>(Borda de Sumarização / Filtro)"]
        E2 --- E3["R03"]
        E2 -- "summary-address </br>/ eigrp stub" --- E4["R04 (Stub)"]
    end

    subgraph OSPF_DOM ["OSPF: Hierarquia Estrita em Duas Camadas"]
        direction LR
        O1["Area 1<br/>(Standard / Stub)"] --- O2["ABR<br/>(Area Border Router)"]
        O2 --- O3["Area 0<br/>(Backbone Obrigatório)"]
        O3 --- O4["ABR"]
        O4 --- O5["Area 2<br/>(NSSA)"]
    end

    style EIGRP_DOM fill:#e8f4f8,stroke:#b8daff
    style OSPF_DOM fill:#f4f8e8,stroke:#c3e6cb
```

* **EIGRP (Domínio Plano por Autonomous System):** O EIGRP **não utiliza áreas** (como *Area 0*, *Stub Area* ou *NSSA*). Todos os roteadores dentro do mesmo número de `autonomous-system` compartilham uma estrutura plana de alcance, na qual a hierarquia e a contenção de *Queries* são construídas manualmente nas interfaces de borda por meio de **sumarização (`summary-address`)**, **roteadores `eigrp stub`** e **filtragem (`distribute-list`)**.
* **OSPF (Hierarquia Estrita em Duas Camadas):** Exige uma área de trânsito central (**Backbone Area 0**) conectando áreas periféricas (*Standard*, *Stub*, *Totally Stubby*, *NSSA*), isolando o banco de dados topológico (*LSDB*) e o cálculo *SPF* dentro de cada área.

## 6. Resumo para Revisão e Próximos Passos

* **Métrica e Escala:** O *Named Mode* calcula **Wide Metrics** de 64 bits ($\text{BW}_{\min}$ escalonada por $65536$ e $\sum \text{Delay}$ em picossegundos) e divide o resultado por `128` (`metric rib-scale`) ao instalar a rota na *RIB*.
* **Engenharia de Caminho:** Alterar `delay` na interface oferece controle previsível sem distorcer QoS ou monitoramento, enquanto `offset-list` adiciona incrementos direcionais por prefixo em `topology base`.
* **ECMP e UCMP:** O EIGRP suporta ECMP (`maximum-paths`) e UCMP (`variance`), exigindo obrigatoriamente que o caminho desigual seja um **Feasible Successor** ($\text{RD} < \text{FD}$) e tenha métrica inferior a $\text{FD} \times \text{variance}$.
* **Filtragem:** O comando `distribute-list prefix <nome> in|out <interface>` sob `topology base` controla a entrada na *Topology Table* ou o anúncio aos vizinhos sem reiniciar a adjacência.

## 🧪 Pronto para Testar seu Conhecimento?

Parabéns por concluir a base teórica de **Cálculo de Métrica, Wide Metrics, ECMP, UCMP (`variance`) e Filtragem de Rotas no EIGRP** (Tópico 3.2.a do CCNP ENCOR)!

Revise os conceitos críticos antes de partir para a bancada prática no EVE-NG:

- **Métrica Clássica vs. Wide Metrics:** Escala clássica de `32 bits` (fator `256`, satura em `10 Gbps`) vs. escala ampla de `64 bits` no *Named Mode* (fator `65536`, suporte até `4,2 Tbps` e divisão por `rib-scale 128` para a *RIB*).
- **ECMP (*Equal-Cost Multipath*):** Balanceamento entre múltiplos *Successors* com métrica composta idêntica (`maximum-paths`, padrão `4`).
- **UCMP (*Unequal-Cost Multipath*):** Exige **ambas** as condições simultaneamente: ser *Feasible Successor* ($\text{RD} < \text{FD}_{\text{Successor}}$) **e** ter métrica inferior ao teto $\text{FD}_{\text{Successor}} \times \text{variance}$.
- **Filtragem de Rotas (`distribute-list`):** No *Distance Vector* (EIGRP), pode ser aplicada tanto na entrada (`in`) quanto na saída (`out`) sob `topology base`.

Agora é o momento de consolidar o aprendizado e testar sua rapidez e precisão em questões no mesmo formato cobrado no exame de certificação.

---

👉 **Acesse os simulados de Métrica Composta, Wide Metrics, ECMP, UCMP e Filtragem no EIGRP (CCNP ENCOR 350-401)**

🔗 [Abrir Simulados — Módulo 09](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/)

**Simulados temáticos:**

1. [Componentes Vetoriais (BW mínima e Delay acumulado) e Fórmula Clássica (32 bits)](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/01.html)
2. [Wide Metrics (64 bits) no Named Mode e Conversão para RIB (rib-scale 128)](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/02.html)
3. [Engenharia de Tráfego: Ajuste de Delay vs. Bandwidth e Offset-List](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/03.html)
4. [Balanceamento de Carga Igual (ECMP) e Desigual (UCMP com variance e traffic-share)](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/04.html)
5. [Filtragem de Rotas (distribute-list in/out) e Escopo de Domínio EIGRP vs. Áreas OSPF](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/05.html)

**Simulado completo do Módulo 09:** [50 questões — 75 minutos](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/completo.html)

**📊 Painel de Estatísticas:** [Acompanhe seu desempenho](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/09%20-%20Metrica_Composta_Wide_Metrics_ECMP_UCMP_Filtragem/Arquivos/Simulado/dashboard.html)

---

## 🧪 Próximos Passos

Aplicar esses conceitos diretamente na bancada redundante de quatro roteadores (`R01`, `R02`, `R03` e `R04`) no **EVE-NG** utilizando **EIGRP Named Mode**, validando em laboratório:

1. **Manipulação de Métrica e ECMP/UCMP:** Ajuste de `delay`, medição da *Wide Metric* vs. métrica instalada na *RIB* e ativação de `variance` para observar o balanceamento desigual (`traffic share count`).
2. **Filtragem de Prefixos:** Aplicação de `distribute-list` com *Prefix-List* em `topology base` para controlar a seleção de caminhos e o anúncio seletivo das redes `10.44.1.0/24` a `10.44.3.0/24`.