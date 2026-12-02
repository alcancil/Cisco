# Layer 3 Infrastructure: EIGRP (Parte 04) — Formação de Vizinhança vs. Adjacência, Requisitos Obrigatórios e Métricas K

- [Layer 3 Infrastructure: EIGRP (Parte 04) — Formação de Vizinhança vs. Adjacência, Requisitos Obrigatórios e Métricas K](#layer-3-infrastructure-eigrp-parte-04--formação-de-vizinhança-vs-adjacência-requisitos-obrigatórios-e-métricas-k)
  - [🎯 Objetivo e Contexto na Trilha CCNP ENCOR (350-401)](#-objetivo-e-contexto-na-trilha-ccnp-encor-350-401)
  - [Como Este Documento Deve Ser Lido](#como-este-documento-deve-ser-lido)
  - [1. Vizinhança vs. Adjacência: Qual é a Diferença Real?](#1-vizinhança-vs-adjacência-qual-é-a-diferença-real)
    - [Todo Roteador Adjacente é Vizinho, mas Todo Vizinho é Adjacente?](#todo-roteador-adjacente-é-vizinho-mas-todo-vizinho-é-adjacente)
    - [Fluxograma de Evolução: Da Descoberta à Troca de Rotas](#fluxograma-de-evolução-da-descoberta-à-troca-de-rotas)
  - [2. Os 4 Pilares Obrigatórios para Formar Adjacência no EIGRP](#2-os-4-pilares-obrigatórios-para-formar-adjacência-no-eigrp)
    - [Tabela de Diagnóstico: O Que Bloqueia vs. O Que Não Bloqueia a Adjacência](#tabela-de-diagnóstico-o-que-bloqueia-vs-o-que-não-bloqueia-a-adjacência)
    - [Pegadinha Clássica de Prova: Hello/Hold Timers e Router-ID](#pegadinha-clássica-de-prova-hellohold-timers-e-router-id)
  - [3. Métricas K (K-Values): Os Pesos da Decisão no EIGRP](#3-métricas-k-k-values-os-pesos-da-decisão-no-eigrp)
    - [Papel Detalhado de Cada Coeficiente (K1 a K5 e K6 no Named Mode)](#papel-detalhado-de-cada-coeficiente-k1-a-k5-e-k6-no-named-mode)
    - [Por Que a Cisco Mantém Apenas K1 e K3 Ativos por Padrão?](#por-que-a-cisco-mantém-apenas-k1-e-k3-ativos-por-padrão)
    - [Como os K-Values Afetam a Adjacência e a Fórmula de Métrica](#como-os-k-values-afetam-a-adjacência-e-a-fórmula-de-métrica)
  - [4. Roteiro de Preparação para os Laboratórios de Troubleshooting](#4-roteiro-de-preparação-para-os-laboratórios-de-troubleshooting)
  - [5. Resumo Executivo para Revisão e Próximos Passos](#5-resumo-executivo-para-revisão-e-próximos-passos)
  - [🧪 Pronto para Testar seu Conhecimento?](#-pronto-para-testar-seu-conhecimento)
  - [🧪 Próximos Passos](#-próximos-passos)

---

## 🎯 Objetivo e Contexto na Trilha CCNP ENCOR (350-401)

Este documento aprofunda um dos pontos mais decisivos para **operação, arquitetura e troubleshooting de redes corporativas** na trilha **CCNP ENCOR 350-401** (tópico **3.2.a**): a distinção técnica entre **descoberta de vizinhança** e **formação de adjacência** no EIGRP, os parâmetros obrigatórios que validam uma relação entre pares e o funcionamento detalhado dos coeficientes **K-Values (`K1` a `K5`)**.

---

## Como Este Documento Deve Ser Lido

A leitura segue uma progressão lógica da teoria de protocolo até o diagnóstico prático em bancada:

1. **Conceito Fundamental:** Compreenda a fronteira entre enxergar um vizinho no enlace e efetivamente estabelecer adjacência para sincronizar tabelas de roteamento.
2. **Critérios de Adjacência:** Domine os requisitos que precisam coincidir nos pacotes *Hello* (e as pegadinhas clássicas de prova, como *timers* assimétricos e *Router-ID*).
3. **Anatomia dos K-Values:** Entenda o papel matemático e operacional de cada constante `K`, por que apenas `K1` e `K3` vêm ativos por padrão e o impacto de alterá-los.
4. **Ponte para Laboratórios:** Prepare o raciocínio para quebrar e corrigir cenários reais de adjacência nos próximos laboratórios práticos.

---

## 1. Vizinhança vs. Adjacência: Qual é a Diferença Real?

No estudo de protocolos de roteamento dinâmico, os termos **vizinho (*neighbor*)** e **adjacente (*adjacent*)** são frequentemente usados como sinônimos no dia a dia, mas representam **dois estágios distintos** na comunicação entre roteadores:

- **Vizinhança (*Neighbor Relationship*):** É o estágio inicial de **descoberta e alcance mútuo**. Dois roteadores tornam-se vizinhos quando estão conectados a um mesmo segmento de rede (ou enlace lógico) e conseguem enviar e receber pacotes de controle básico (*Hello*) entre si, validando que o outro lado está ativo.
- **Adjacência (*Neighbor Adjacency*):** É o estágio avançado de **confiança e sincronização operacional**. Após validar que os parâmetros obrigatórios do protocolo são compatíveis, os roteadores estabelecem uma relação formal que os autoriza a trocar e processar atualizações de roteamento (*Updates*) e manter suas tabelas de topologia sincronizadas.

### Todo Roteador Adjacente é Vizinho, mas Todo Vizinho é Adjacente?

A resposta técnica para essa pergunta esclarece grande parte do comportamento dos IGPs modernos:

1. **Para ser adjacente, um roteador precisa ser vizinho primeiro?**  
   **Sim, obrigatoriamente.** Nenhum roteador troca tabelas de topologia ou instala rotas de um par que não tenha sido previamente descoberto e validado na camada de vizinhança. A descoberta é o pré-requisito da adjacência.
2. **Um roteador pode ser vizinho e não ser adjacente?**  
   **Sim.** Em protocolos *Link-State* como o **OSPF**, por exemplo, dois roteadores *DROther* em um segmento Ethernet descobrem-se mutuamente e permanecem como **vizinhos** no estado *2-Way*, mas **não formam adjacência completa** entre si (formando adjacência apenas com o *DR* e o *BDR*).  
   Já no **EIGRP**, o processo é projetado para evoluir imediatamente da descoberta para a adjacência assim que os parâmetros do *Hello* são validados — porém, se houver divergência em parâmetros como *K-Values*, *AS* ou *autenticação*, os roteadores chegam a **enxergar os pacotes *Hello* um do outro no enlace, mas recusam a formação de adjacência** e não trocam rotas.

### Fluxograma de Evolução: Da Descoberta à Troca de Rotas

```mermaid
flowchart TD
    A[Interface Ativa no EIGRP e Sem passive-interface] --> B[Envia Pacotes Hello Multicast: 224.0.0.10 / FF02::A]
    B --> C{Recebeu Hello do Par no Enlace?}
    C -- Não --> D[Sem Descoberta: Checar Link, ACLs, MTU ou passive-interface]
    C -- Sim --> E{Valida Requisitos Obrigatórios: AS, K-Values, Sub-rede / Link-Local e Auth}
    E -- Falhou --> F[Adjacência Recusada: Log de Mismatch no Console / Sem Troca de Rotas]
    E -- Validado --> G[Adjacência Estabelecida na Neighbor Table]
    G --> H[Troca Inicial de Updates via RTP + Confirmação ACK]
    H --> I[Sincronização da Topology Table e Cálculo DUAL]

    style D fill:#f8d7da,color:#721c24,stroke:#f5c6cb
    style F fill:#fff3cd,color:#856404,stroke:#ffeeba
    style G fill:#d4edda,color:#155724,stroke:#c3e6cb
    style I fill:#cce5ff,color:#004085,stroke:#b8daff
```

![EIGRP_VIZINHANCA_VS_ADJACENCIA](./Imagens/01.png)

---

## 2. Os 4 Pilares Obrigatórios para Formar Adjacência no EIGRP

Para que dois roteadores ultrapassem a descoberta inicial e consolidem uma **adjacência EIGRP**, quatro condições técnicas precisam ser satisfeitas simultaneamente:

1. **Mesmo Número de Autonomous System (`AS Number`):**  
   O processo EIGRP configurado em ambos os roteadores deve pertencer ao mesmo domínio administrativo (`router eigrp <AS>` ou `autonomous-system <AS>` no *Named Mode*). Pacotes *Hello* recebidos com AS distinto são descartados.
2. **Mesmos Pesos de Métrica (`K-Values`):**  
   Os cinco coeficientes da fórmula de cálculo (`K1`, `K2`, `K3`, `K4`, `K5`) anunciados dentro do pacote *Hello* devem ser **100% idênticos** entre os vizinhos. Qualquer divergência gera erro explícito de `K-value mismatch` e derruba ou impede a adjacência.
3. **Compatibilidade de Sub-rede (IPv4) ou Endereço Link-Local Válido (IPv6):**  
   - **Em IPv4:** O endereço IP de origem do *Hello* deve pertencer à **mesma sub-rede primária** da interface que o recebe. Se um lado estiver com máscara `/24` e o outro em outra rede primária, o EIGRP registra `not on common subnet` e não forma adjacência.
   - **Em IPv6:** A comunicação ocorre via endereços **Link-Local (`FE80::/10`)**. Não é obrigatório que os endereços *Global Unicast* estejam no mesmo prefixo, mas o endereço *Link-Local* deve estar ativo e único no enlace.
4. **Autenticação Compatível (quando configurada):**  
   Se um roteador exige autenticação (*MD5* no *Classic Mode* ou *MD5 / HMAC-SHA-256* no *Named Mode*), o vizinho deve possuir o mesmo modo criptográfico, *Key ID* válido na janela de tempo e *key-string* idêntica.

### Tabela de Diagnóstico: O Que Bloqueia vs. O Que Não Bloqueia a Adjacência

| Parâmetro Analisado           | Exige Igualdade?                   | Impacto Quando Diverge                                                 | Sintoma / Log Típico no Cisco IOS                                     |
| :---                          | :---:                              | :---                                                                   | :---                                                                  |
| **Autonomous System (AS)**    | **Sim**                            | Bloqueia totalmente a adjacência                                       | Vizinho não aparece em `show ip eigrp neighbors`                      |
| **K-Values (`K1` a `K5`)**    | **Sim**                            | Derruba ou impede a adjacência imediatamente                           | `%DUAL-5-NBRCHANGE: ... Neighbor ... is down: K-value mismatch`       |
| **Sub-rede Primária (IPv4)**  | **Sim**                            | Bloqueia a adjacência no enlace                                        | `%DUAL-5-NBRCHANGE: ... Neighbor ... is down: not on common subnet`   |
| **Autenticação (Key / Modo)** | **Sim**                            | Bloqueia a adjacência                                                  | `%DUAL-5-NBRCHANGE: ... Neighbor ... is down: authentication failure` |
| **Interface Passiva**         | **Não pode estar ativa no enlace** | Impede envio e recebimento de *Hellos*                                 | Nenhuma adjacência formada naquela interface                          |
| **Hello Timer / Hold Time**   | **Não**                            | Adjacência **forma normalmente** (exceto se *Hold* < *Hello* do par)   | Vizinho sobe com *Hold Time* anunciado pelo vizinho                   |
| **Router-ID (RID)**           | **Não (para adjacência)**          | Adjacência forma, mas RID duplicado causa problemas com rotas externas | Rotas externas redistribuídas podem ser ignoradas                     |

![EIGRP_PILARES_ADJACENCIA](./Imagens/02.png)

### Pegadinha Clássica de Prova: Hello/Hold Timers e Router-ID

Dois comportamentos do EIGRP costumam gerar dúvidas em análises de *troubleshooting* e questões de certificação:

- **Timers Assimétricos Funcionam:** Diferente do OSPF, o EIGRP **não compara** se o *Hello Interval* e o *Hold Time* configurados nos dois lados são iguais. Cada roteador insere dentro do seu próprio pacote *Hello* o valor de *Hold Time* que o vizinho deve usar para monitorá-lo. Portanto, se `R1` usa `5s / 15s` e `R2` usa `10s / 30s`, **a adjacência sobe perfeitamente** — `R2` aguardará `15s` por `R1`, e `R1` aguardará `30s` por `R2`. O único cuidado operacional é nunca configurar um *Hold Time* local menor que o *Hello Interval* do vizinho, o que faria a adjacência cair e subir repetidamente (*flapping*).
- **Router-ID Duplicado:** Dois roteadores EIGRP com o mesmo `eigrp router-id` **ainda formam adjacência** entre si (ao contrário do OSPF, onde RID duplicado no mesmo segmento impede a adjacência). No entanto, o EIGRP utiliza o *Router-ID* para prevenção de loops em **rotas externas** (redistribuídas), fazendo com que rotas externas originadas por um roteador com o mesmo RID sejam descartadas pelo vizinho.

---

## 3. Métricas K (K-Values): Os Pesos da Decisão no EIGRP

Para calcular o custo de um caminho sem depender apenas da contagem de saltos, o EIGRP utiliza uma **métrica composta** controlada por cinco coeficientes multiplicadores conhecidos como **K-Values (`K1` a `K5`)**. Eles funcionam como "chaves de ativação" que determinam quais características físicas e dinâmicas do enlace entrarão na fórmula matemática do DUAL.

### Papel Detalhado de Cada Coeficiente (K1 a K5 e K6 no Named Mode)

| Coeficiente | Parâmetro Associado                  | Valor Padrão | Unidade / Escala                          | Função na Fórmula de Métrica                                                                                                                                      |
| :---:       | :---                                 | :---:        | :---                                      | :---                                                                                                                                                              |
| **`K1`**    | **Bandwidth (Largura de Banda)**     | **`1`**      | Kbps (menor banda do trajeto)             | Identifica o **gargalo** do caminho (`10^7 / menor bandwidth` na métrica clássica). Quanto maior a banda, menor o custo.                                          |
| **`K2`**    | **Load (Carga do Enlace)**           | **`0`**      | `1` a `255` (`255` = 100% saturado)       | Pondera a taxa de utilização atual da interface no cálculo de banda. Desativado por padrão.                                                                       |
| **`K3`**    | **Delay (Atraso Acumulado)**         | **`1`**      | Dezenas de microssegundos (`µs / 10`)     | Soma o atraso de todas as interfaces de saída ao longo do caminho até o destino.                                                                                  |
| **`K4`**    | **Reliability (Confiabilidade)**     | **`0`**      | `1` a `255` (`255` = 100% confiável)      | Mede a taxa histórica de erros/perdas de quadros na interface. Desativado por padrão.                                                                             |
| **`K5`**    | **MTU / Fator de Confiabilidade**    | **`0`**      | Controle condicional na fórmula           | Quando `K5 > 0`, ativa o termo multiplicador `K5 / (Reliability + K4)` na fórmula clássica. (O MTU em si é enviado nos *Updates*, mas não entra na conta padrão). |
| **`K6`**    | **Extended Attributes (Named Mode)** | **`0`**      | *Jitter*, *Energy* e atributos estendidos | Presente apenas nas **Wide Metrics (64 bits)** do *Named Mode* para futuras métricas de desempenho.                                                               |

### Por Que a Cisco Mantém Apenas K1 e K3 Ativos por Padrão?

Por padrão, todo roteador Cisco inicia com **`K1 = 1, K2 = 0, K3 = 1, K4 = 0, K5 = 0`** (e `K6 = 0` no *Named Mode*). Essa escolha não é acidental:

- **Estabilidade de Topologia:** *Bandwidth* (`K1`) e *Delay* (`K3`) são atributos **estáticos** configurados nas interfaces — eles só mudam se um enlace cair ou se o administrador alterar manualmente a configuração.
- **Prevenção de Instabilidade (*Route Flapping*):** *Load* (`K2`) e *Reliability* (`K4`) são métricas **dinâmicas** que flutuam em tempo real conforme o tráfego da rede sobe ou desce. Se fossem habilitadas, qualquer pico momentâneo de tráfego faria o roteador recalcular métricas, trocar o *Successor*, disparar *Updates* e alternar caminhos continuamente, causando oscilação severa na tabela de roteamento.

### Como os K-Values Afetam a Adjacência e a Fórmula de Métrica

Os *K-Values* exercem **duplo impacto** no protocolo:

1. **Na Adjacência (Controle de Vizinhos):** Os valores de `K1` a `K5` são carregados dentro de cada pacote *Hello*. Se o administrador alterar o comando `metric weights` apenas em um roteador, os vizinhos detectam que a política de cálculo divergiu e **encerram imediatamente a adjacência** para evitar inconsistências e loops de roteamento.
2. **No Cálculo de Custo (Fórmula Clássica Completa):**  
   Quando considerados todos os coeficientes clássicos, a expressão completa do EIGRP é:

   $$\text{Métrica} = 256 \times \left[ \left( K_1 \times \text{BW}_{\text{min}} + \frac{K_2 \times \text{BW}_{\text{min}}}{256 - \text{Load}} + K_3 \times \text{Delay}_{\text{total}} \right) \times \frac{K_5}{\text{Reliability} + K_4} \right]$$

   *(Nota matemática: quando `K5 = 0`, o termo final $\frac{K_5}{\text{Reliability} + K_4}$ é omitido — assumindo fator `1` para não zerar a métrica — e, com `K1 = 1, K2 = 0, K3 = 1, K4 = 0, K5 = 0`, a fórmula reduz-se exatamente à expressão padrão de **Bandwidth + Delay** multiplicada por `256`.)*

```text
! --- Exemplo de configuração de K-Values (deve ser idêntica em todos os vizinhos) ---
R1(config)# router eigrp 100
R1(config-router)# metric weights 0 1 0 1 0 0
!                                 | | | | | |
!                                 | | | | | +-- K5 (padrão 0)
!                                 | | | | +---- K4 (padrão 0)
!                                 | | | +------ K3 (padrão 1 - Delay)
!                                 | | +-------- K2 (padrão 0)
!                                 | +---------- K1 (padrão 1 - Bandwidth)
!                                 +------------ TOS (sempre 0)
```

![EIGRP_K_VALUES_ANATOMIA](./Imagens/03.png)

---

## 4. Roteiro de Preparação para os Laboratórios de Troubleshooting

Com o domínio da diferença entre **vizinhança** e **adjacência** e do papel dos **K-Values**, os próximos laboratórios práticos (`Lab 04` em diante) seguirão uma metodologia de **injeção controlada de falhas (*break-and-fix*)**:

```mermaid
flowchart LR
    S1["Cenário 01:<br/>Bloqueio de Descoberta<br/>(passive-interface / Sub-rede)"] --> S2["Cenário 02:<br/>Recusa de Adjacência<br/>(AS Number Mismatch)"]
    S2 --> S3["Cenário 03:<br/>Política de Métrica<br/>(K-Values Mismatch)"]
    S3 --> S4["Cenário 04:<br/>Segurança de Pares<br/>(Autenticação MD5 / SHA-256)"]
    S4 --> S5["Cenário 05:<br/>Validação de Prova<br/>(Timers Assimétricos Funcionando)"]

    style S1 fill:#f8d7da,color:#721c24,stroke:#f5c6cb
    style S2 fill:#f8d7da,color:#721c24,stroke:#f5c6cb
    style S3 fill:#fff3cd,color:#856404,stroke:#ffeeba
    style S4 fill:#fff3cd,color:#856404,stroke:#ffeeba
    style S5 fill:#d4edda,color:#155724,stroke:#c3e6cb
```

1. **Cenário 01 — Falha na Descoberta:** Configurar `passive-interface` no enlace entre `R01` e `R02` (ou alterar a máscara/sub-rede IPv4) para observar a ausência total de pacotes *Hello* trocados ou o erro `not on common subnet`.
2. **Cenário 02 — Falha de Domínio (`AS Mismatch`):** Configurar processos com números de *Autonomous System* diferentes entre vizinhos e validar por que os *Hellos* chegam na interface, mas a tabela de vizinhos permanece vazia.
3. **Cenário 03 — Falha de Métrica (`K-Value Mismatch`):** Alterar `metric weights` (ativando `K2`, por exemplo) apenas em `R02`, capturar a mensagem de console `%DUAL-5-NBRCHANGE ... K-value mismatch` e restaurar a simetria.
4. **Cenário 04 — Falha de Autenticação:** Aplicar `key chain` divergente entre os pares, diagnosticar com `debug eigrp packets` e corrigir a sincronização de chaves.
5. **Cenário 05 — Teste de Timers Assimétricos:** Alterar `hello-interval` e `hold-time` apenas em `R01` (`10s / 30s`) mantendo o padrão em `R02` (`5s / 15s`), comprovando na prática que a adjacência permanece estável.

---

## 5. Resumo Executivo para Revisão e Próximos Passos

- **Vizinhança vs. Adjacência:** Todo roteador adjacente precisa ser descoberto como vizinho primeiro, mas receber pacotes *Hello* no enlace não garante adjacência caso os parâmetros obrigatórios divirjam.
- **Requisitos de Adjacência EIGRP:** Exigem igualdade estrita de **AS Number**, **K-Values**, **sub-rede primária** (em IPv4, ou *Link-Local* válido em IPv6) e **autenticação** (quando habilitada).
- **Timers e Router-ID:** Timers de *Hello* e *Hold Time* **não precisam ser idênticos** entre vizinhos; *Router-ID* duplicado não derruba adjacência, mas afeta rotas externas redistribuídas.
- **K-Values (`K1` a `K5`):** Apenas **`K1` (Bandwidth)** e **`K3` (Delay)** vêm ativos por padrão (`1 0 1 0 0`) para garantir estabilidade de roteamento, evitando oscilações causadas por métricas dinâmicas (`K2` *Load* e `K4` *Reliability*).

**Próximo passo:** Avançar para o **Guia Prático de Laboratórios de Troubleshooting EIGRP (`Lab 04` a `Lab 08`)**, aplicando cada um desses cenários de quebra e correção no ambiente de laboratório com validação via CLI e captura de pacotes.

## 🧪 Pronto para Testar seu Conhecimento?

Parabéns por concluir a teoria da **Parte 04 de EIGRP** — **Formação de Vizinhança vs. Adjacência, Requisitos Obrigatórios e Métricas K** (Tópico 3.2.a do CCNP ENCOR)!

Agora é o momento de consolidar o aprendizado e testar sua rapidez e precisão em questões no mesmo formato cobrado no exame de certificação.

👉 **Acesse os simulados da Parte 04 de EIGRP (CCNP ENCOR 350-401)**

🔗 [Abrir Simulados de EIGRP — Parte 04](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/05%20-%20EIGRP_Vizinhanca_Adjacencia_M%C3%A9tricas_K/Arquivos/Simulado/)

**Simulados temáticos:**

1. [Vizinhança vs. Adjacência: Descoberta, Hello e Troca de Rotas](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/05%20-%20EIGRP_Vizinhanca_Adjacencia_M%C3%A9tricas_K/Arquivos/Simulado/01.html)
2. [Requisitos Obrigatórios de Adjacência: AS, K-Values, Sub-rede e Autenticação](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/05%20-%20EIGRP_Vizinhanca_Adjacencia_M%C3%A9tricas_K/Arquivos/Simulado/02.html)
3. [Diagnóstico de Falhas e Pegadinhas de Prova: Timers Assimétricos e Router-ID](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/05%20-%20EIGRP_Vizinhanca_Adjacencia_M%C3%A9tricas_K/Arquivos/Simulado/03.html)
4. [Anatomia dos K-Values (K1 a K5 / K6) e Comando `metric weights`](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/05%20-%20EIGRP_Vizinhanca_Adjacencia_M%C3%A9tricas_K/Arquivos/Simulado/04.html)
5. [Estabilidade de Topologia, Route Flapping e Fórmula de Métrica EIGRP](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/05%20-%20EIGRP_Vizinhanca_Adjacencia_M%C3%A9tricas_K/Arquivos/Simulado/05.html)

**Simulado completo da Parte 04:** [50 questões — 75 minutos](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/05%20-%20EIGRP_Vizinhanca_Adjacencia_M%C3%A9tricas_K/Arquivos/Simulado/completo.html)

**📊 Painel de Estatísticas:** [Acompanhe seu desempenho](https://alcancil.github.io/Cisco/CCNP%20350-401%20ENCOR/03%20-%20Infrastructure/05%20-%20EIGRP/05%20-%20EIGRP_Vizinhanca_Adjacencia_M%C3%A9tricas_K/Arquivos/Simulado/dashboard.html)

## 🧪 Próximos Passos

Avançar para o **Guia Prático de Laboratórios de Troubleshooting EIGRP (`Lab 04` a `Lab 08`)** — simulando e corrigindo cenários de bloqueio de descoberta (`passive-interface` / sub-rede), divergência de *AS* e *K-Values*, falha de autenticação e validação de *timers* assimétricos em laboratório antes de avançar para *OSPF* e comparativos do tópico **3.2.a**.

