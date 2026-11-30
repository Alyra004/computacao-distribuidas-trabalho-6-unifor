# Trabalho 6 – Comparação de Tecnologias de Invocação de Serviços Remotos

**Universidade de Fortaleza (UNIFOR)**  
**Disciplina:** Computação Distribuída / Sistemas Distribuídos  
**Professor:** Nabor C. Mendonça  

---

## 👥 Equipe

| Nome | Matrícula |
| :--- | :---: |
| **Amanda Lira Andrade Botelho** | 2320291 |
| **João Igor Vidal de Andrade** | 2320296 |
| **Raquel Albuquerque Quirino** | 2320325 |

---

## 1. Objetivo e Decisão Arquitetural

Este repositório implementa e compara quatro tecnologias de invocação de serviços remotos — **REST**, **SOAP**, **GraphQL** e **gRPC** — através de um **serviço de streaming de músicas**, seguido de **testes de carga comparativos** sob diferentes regimes de concorrência.

Seguindo a orientação definida em sala (**Opção B**):
- Cada entrega implementa **toda a interface da API em uma única tecnologia** (sem misturar protocolos na mesma API).
- São mantidas **8 entregas independentes** (4 protocolos × 2 linguagens: **Python** e **Java**), com **reaproveitamento do núcleo de domínio, repositório e regras de negócio** (`common`) entre as APIs de uma mesma linguagem.

| Tecnologia | Entrega Python | Porta Python | Entrega Java | Porta Java |
| :--- | :--- | :---: | :--- | :---: |
| **REST** | `python/rest_api` (FastAPI) | `8001` | `java/rest-api` (Spring Boot Web) | `8081` |
| **SOAP** | `python/soap_api` (FastAPI + XML/WSDL) | `8002` | `java/soap-api` (Spring Boot + XML/WSDL) | `8082` |
| **GraphQL** | `python/graphql_api` (Strawberry + FastAPI) | `8003` | `java/graphql-api` (Spring for GraphQL) | `8083` |
| **gRPC** | `python/grpc_api` (`grpcio`) | `50051` | `java/grpc-api` (`grpc-java` / Netty) | `50052` |

---

## 2. Modelo de Domínio e Operações Obrigatórias

O serviço gerencia (**criação, consulta, alteração e remoção**) três tipos de recursos relacionados entre si:

```mermaid
classDiagram
    class ColecaoUsuarios {
        <<coleção>>
    }
    class Usuario {
        +String id
        +String nome
        +int idade
    }
    class ColecaoPlaylists {
        <<coleção>>
    }
    class Playlist {
        +String id
        +String nome
    }
    class ColecaoMusicas {
        <<coleção>>
    }
    class Musica {
        +String id
        +String nome
        +String artista
    }

    ColecaoUsuarios "1" --> "0..*" Usuario
    Usuario "1" --> "1..1" ColecaoPlaylists
    ColecaoPlaylists "1" --> "0..*" Playlist
    ColecaoMusicas "1" --> "0..*" Musica
    Musica "1..*" <--> "0..*" Playlist
```

### Consultas Relacionais Obrigatórias (Especificação)
Todas as 8 APIs devem permitir:
1. Listar os dados de **todos os usuários** do serviço.
2. Listar os dados de **todas as músicas** mantidas pelo serviço.
3. Listar os dados de **todas as playlists de um determinado usuário**.
4. Listar os dados de **todas as músicas de uma determinada playlist**.
5. Listar os dados de **todas as playlists que contêm uma determinada música**.

Além das operações completas de **CRUD** para `Usuario`, `Musica` e `Playlist` (incluindo associação e remoção de músicas em playlists).

---

## 3. Estrutura do Repositório

```text
.
├── docs/                          # Enunciado em PDF e coleção do Insomnia
│   └── insomnia_collection.json   # Coleção Insomnia v4 (REST, SOAP, GraphQL e gRPC)
├── contracts/                     # Contratos neutros de linguagem e dados iniciais
│   ├── openapi/openapi.yaml       # Especificação OpenAPI 3.0 (REST)
│   ├── soap/streaming.wsdl        # Contrato WSDL 1.1 + XSD (SOAP)
│   ├── soap/playground.html       # Interface web interativa para chamadas SOAP
│   ├── graphql/schema.graphql     # Schema GraphQL SDL
│   ├── proto/streaming.proto      # Contrato Protobuf (gRPC)
│   └── seed/                      # Datasets determinísticos compartilhados
│       ├── initial_data.json      # Massa pequena legível para demonstração
│       └── seed_large.json        # Massa única de benchmark (100u, 2.000m, 1.000p × 100m)
├── python/                        # Ecossistema Python (núcleo comum + 4 APIs)
│   ├── common/                    # Modelos, repositório em memória e StreamingService
│   ├── rest_api/                  # API REST (porta 8001)
│   ├── soap_api/                  # API SOAP (porta 8002)
│   ├── graphql_api/               # API GraphQL (porta 8003)
│   ├── grpc_api/                  # API gRPC (porta 50051)
│   ├── Dockerfile
│   └── requirements.txt
├── java/                          # Projeto Maven multi-módulo (Java 25 LTS+)
│   ├── pom.xml                    # Parent POM
│   ├── common/                    # Modelos, repositório em memória e StreamingService
│   ├── rest-api/                  # API REST (porta 8081)
│   ├── soap-api/                  # API SOAP (porta 8082)
│   ├── graphql-api/               # API GraphQL (porta 8083)
│   ├── grpc-api/                  # API gRPC (porta 50052)
│   └── Dockerfile
├── load_tests/                    # Testes de carga multi-protocolo (Locust)
│   └── locustfile.py
├── scripts/                       # Gerador de massa, demo, smoke tests, benchmarks e gráficos
│   ├── generate_seed.py
│   ├── demo_apis.py
│   ├── smoke_test.py
│   ├── run_benchmarks.py
│   └── plot_results.py
├── results/                       # CSVs brutos dos testes de carga
├── graficos/                      # Gráficos comparativos gerados
├── docker-compose.yml             # Orquestração dos 8 serviços
├── .env.example
└── .gitignore
```

---

## 4. Como Executar

### 4.1 Ambiente Python (Local com `.venv`)

```powershell
# Criar e ativar o ambiente virtual (testado em Python 3.14.3; Docker usa Python 3.12)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r python/requirements.txt

# Definir PYTHONPATH e gerar os stubs gRPC a partir de contracts/proto/streaming.proto
$env:PYTHONPATH="python"
python -m grpc_api.generate_proto

# Subir cada serviço Python (a partir da raiz do repositório, com PYTHONPATH="python")
uvicorn rest_api.main:app --port 8001
uvicorn soap_api.main:app --port 8002
uvicorn graphql_api.main:app --port 8003
python -m grpc_api.main
```

### 4.2 Ambiente Java (Local com Maven)

```powershell
cd java
mvn clean package -DskipTests

# Executar cada módulo
java -jar rest-api/target/rest-api-1.0.0.jar
java -jar soap-api/target/soap-api-1.0.0.jar
java -jar graphql-api/target/graphql-api-1.0.0.jar
java -jar grpc-api/target/grpc-api-1.0.0.jar
```

### 4.3 Subir todos os 8 serviços via Docker Compose

```powershell
docker compose up -d --build
```

### 4.4 Demonstração das APIs (Insomnia, Playgrounds e Terminal)

Com os 8 serviços ativos utilizando os dados legíveis de [contracts/seed/initial_data.json](contracts/seed/initial_data.json):

```powershell
$env:SEED_DATA_PATH="/app/contracts/seed/initial_data.json"
docker compose up -d --force-recreate
```

1. **Via Insomnia (REST, SOAP, GraphQL e gRPC em um só lugar):**
   - Importe o arquivo [docs/insomnia_collection.json](docs/insomnia_collection.json) no Insomnia (`Ctrl+I`).
   - Alterne o ambiente entre **`Python (8001-8003 / 50051)`** e **`Java (8081-8083 / 50052)`** para disparar todas as consultas obrigatórias e operações CRUD nas pastas **`1. REST`**, **`2. SOAP`**, **`3. GraphQL`** e **`4. gRPC`**.
2. **Via Interfaces Interativas no Navegador:**
   - **REST (Swagger UI Python):** `http://localhost:8001/docs`
   - **SOAP (Web Playground + WSDL):** `http://localhost:8002/` e `http://localhost:8002/soap?wsdl` (Python) | `http://localhost:8082/` e `http://localhost:8082/soap?wsdl` (Java)
   - **GraphQL (GraphiQL):** `http://localhost:8003/graphql` (Python) e `http://localhost:8083/graphiql` (Java)
3. **Via Script de Demonstração no Terminal:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   python scripts/demo_apis.py
   # ou filtrando por linguagem/tecnologia:
   python scripts/demo_apis.py --techs grpc --langs python java
   ```

---

## 5. Massas de Dados, Smoke Tests, Benchmarks e Gráficos

> Com a `.venv` ativada (`.\.venv\Scripts\Activate.ps1`) ou usando `.\.venv\Scripts\python.exe`:

### 5.1 Gerar a massa de dados realista (`large`)

```powershell
# Gera contracts/seed/seed_large.json (100 usuários, 2.000 músicas, 1.000 playlists com 100 músicas cada)
python scripts/generate_seed.py --profile large

# Para subir o Docker Compose usando o dataset realista:
$env:SEED_DATA_PATH="/app/contracts/seed/seed_large.json"
docker compose up -d --force-recreate
```

### 5.2 Validar os 8 serviços ativos (Smoke Test)

```powershell
python scripts/smoke_test.py --langs python java --techs rest soap graphql grpc
```

### 5.3 Executar baterias Locust e gerar gráficos

```powershell
# Bateria de leitura (5 consultas obrigatórias do Slide 6)
python scripts/run_benchmarks.py --mode docker --dataset large --workload read

# Bateria mista (5 consultas de leitura + criação/remoção concorrente)
python scripts/run_benchmarks.py --mode docker --dataset large --workload mixed

# Bateria de consulta aninhada (1 requisição GraphQL vs. 12 chamadas encadeadas)
python scripts/run_benchmarks.py --mode docker --dataset large --workload nested

# Gerar tabela consolidada e gráficos (latência, p95, RPS, falhas e payload médio em bytes) em graficos/
python scripts/plot_results.py
```

---

## 6. Metodologia dos Testes de Carga

- **Ferramenta e Isolamento de Rede:** **Locust 2.47.0** em modo *headless*, executando em container próprio dentro da rede interna `streaming-net` do Docker Compose (`--mode docker`), eliminando o overhead de *port forwarding* do host Windows.
- **Massa de Dados Única e Realista (`seed_large.json`):** **100 usuários**, **2.000 músicas** e **1.000 playlists** (**10 playlists por usuário**, com **100 músicas por playlist**), garantindo coleções com pelo menos 100 itens para evidenciar diferenças reais de serialização e tráfego de rede.
- **Níveis de Concorrência Avaliados:** **10, 50, 100 e 200** usuários virtuais simultâneos (duração de 30 s por bateria, `wait_time` de 0,2 s a 0,8 s).
- **Perfis de Carga de Trabalho Simétricos (`96` baterias no total = `1` massa × `3` workloads × `8` serviços × `4` concorrências):**
  1. **`large / read`**: 5 consultas obrigatórias de leitura pura.
  2. **`large / mixed`**: 5 consultas de leitura + ciclo concorrente de criação e remoção de usuário.
  3. **`large / nested`**: consulta hierárquica completa (`usuário → 10 playlists → 100 músicas/playlist`), comparando **1 requisição GraphQL** (1.000 músicas retornadas) contra **12 chamadas encadeadas** em REST, SOAP e gRPC.
- **Confiabilidade:** todas as **726.005 requisições** distribuídas nas **96 baterias** foram concluídas com **0 falhas (0,0%)**.

---

## 7. Resultados Consolidados e Gráficos

> Planilha consolidada com todas as 96 baterias: [graficos/tabela_desempenho.csv](graficos/tabela_desempenho.csv)

### 7.1 Leitura Pura (`large / read`, 200 usuários simultâneos)

| Cenário | Reqs Totais | Falhas | Tempo Médio | Mediana (p50) | p95 | Vazão (RPS) | Payload Médio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Java - gRPC** | 7.467 | 0% | **1,98 ms** | **2,0 ms** | **4,0 ms** | 261,75 req/s | **27.091 bytes** |
| **Java - REST** | 7.888 | 0% | 5,95 ms | 4,0 ms | 19,0 ms | **267,97 req/s** | 39.052 bytes |
| **Java - GraphQL** | 7.824 | 0% | 6,34 ms | 4,0 ms | 18,0 ms | 266,46 req/s | 30.395 bytes |
| **Java - SOAP** | 7.881 | 0% | 7,11 ms | 5,0 ms | 21,0 ms | 267,20 req/s | **100.463 bytes** |
| **Python - gRPC** | 6.992 | 0% | **3,19 ms** | **2,0 ms** | **8,0 ms** | 235,53 req/s | **27.312 bytes** |
| **Python - REST** | 7.489 | 0% | 31,38 ms | 18,0 ms | 94,0 ms | 255,42 req/s | 39.568 bytes |
| **Python - SOAP** | 3.113 | 0% | 460,34 ms | 370,0 ms | 940,0 ms | 109,23 req/s | **98.531 bytes** |
| **Python - GraphQL** | 2.164 | 0% | 1.259,11 ms | 1.100,0 ms | 2.200,0 ms | 73,83 req/s | 32.460 bytes |

![Tempo Médio - Large Read](graficos/tempo_medio_large_read.png)
![Percentil 95 - Large Read](graficos/percentil_95_large_read.png)
![Vazão RPS - Large Read](graficos/vazao_rps_large_read.png)
![Tamanho de Payload - Large Read](graficos/tamanho_payload_large_read.png)
![Taxa de Falhas - Large Read](graficos/taxa_falhas_large_read.png)

### 7.2 Carga Mista (`large / mixed`, 200 usuários simultâneos)

| Cenário | Reqs Totais | Falhas | Tempo Médio | Mediana (p50) | p95 | Vazão (RPS) | Payload Médio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Java - gRPC** | 8.484 | 0% | **1,89 ms** | **2,0 ms** | **4,0 ms** | 287,76 req/s | **23.058 bytes** |
| **Java - REST** | 8.551 | 0% | 5,74 ms | 4,0 ms | 16,0 ms | **291,02 req/s** | 33.623 bytes |
| **Java - GraphQL** | 8.537 | 0% | 7,21 ms | 5,0 ms | 20,0 ms | 291,01 req/s | 25.727 bytes |
| **Java - SOAP** | 8.506 | 0% | 9,56 ms | 6,0 ms | 31,0 ms | 289,61 req/s | **83.093 bytes** |
| **Python - gRPC** | 7.023 | 0% | **3,23 ms** | **2,0 ms** | **9,0 ms** | 238,87 req/s | **23.335 bytes** |
| **Python - REST** | 8.172 | 0% | 26,51 ms | 15,0 ms | 82,0 ms | 278,25 req/s | 34.147 bytes |
| **Python - SOAP** | 3.895 | 0% | 385,68 ms | 280,0 ms | 750,0 ms | 132,83 req/s | **83.098 bytes** |
| **Python - GraphQL** | 2.424 | 0% | 1.096,81 ms | 1.000,0 ms | 2.100,0 ms | 82,61 req/s | 28.052 bytes |

![Tempo Médio - Large Mixed](graficos/tempo_medio_large_mixed.png)
![Percentil 95 - Large Mixed](graficos/percentil_95_large_mixed.png)
![Vazão RPS - Large Mixed](graficos/vazao_rps_large_mixed.png)
![Tamanho de Payload - Large Mixed](graficos/tamanho_payload_large_mixed.png)
![Taxa de Falhas - Large Mixed](graficos/taxa_falhas_large_mixed.png)

### 7.3 Consultas Aninhadas (`large / nested`, 200 usuários simultâneos)

| Cenário | Reqs Totais | Falhas | Tempo Médio | Mediana (p50) | p95 | Vazão (RPS) | Payload Médio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Java - gRPC** | 33.072 | 0% | **0,97 ms** | **1,0 ms** | **2,0 ms** | 945,28 req/s | **4.244 bytes** |
| **Java - GraphQL** *(1 req/ciclo)* | 7.844 | 0% | 8,45 ms | 6,0 ms | 25,0 ms | 266,90 req/s | 46.850 bytes |
| **Java - REST** | 27.831 | 0% | 96,14 ms | 95,0 ms | 200,0 ms | **962,38 req/s** | 6.434 bytes |
| **Java - SOAP** | 23.287 | 0% | 122,59 ms | 120,0 ms | 260,0 ms | 802,55 req/s | 13.907 bytes |
| **Python - gRPC** | 20.796 | 0% | **1,64 ms** | **1,0 ms** | **3,0 ms** | 583,99 req/s | **4.244 bytes** |
| **Python - REST** | 25.692 | 0% | 113,81 ms | 110,0 ms | 220,0 ms | 869,82 req/s | 6.429 bytes |
| **Python - SOAP** | 20.160 | 0% | 154,23 ms | 140,0 ms | 340,0 ms | 687,53 req/s | 13.909 bytes |
| **Python - GraphQL** *(1 req/ciclo)* | 1.388 | 0% | 1.742,63 ms | 1.600,0 ms | 2.700,0 ms | 47,31 req/s | 48.418 bytes |

![Tempo Médio - Large Nested](graficos/tempo_medio_large_nested.png)
![Percentil 95 - Large Nested](graficos/percentil_95_large_nested.png)
![Vazão RPS - Large Nested](graficos/vazao_rps_large_nested.png)
![Tamanho de Payload - Large Nested](graficos/tamanho_payload_large_nested.png)
![Taxa de Falhas - Large Nested](graficos/taxa_falhas_large_nested.png)

---

## 8. Análise Crítica e Principais Conclusões Técnicas

1. **Impacto da Serialização no Tamanho de Payload (`large / read`):**
   - **SOAP (XML)** gerou payloads médios de **~98,5 KB a 100,5 KB** (chegando a >250 KB em `listar_musicas`), cerca de **2,5× maiores que REST (JSON, ~39,3 KB)** e **3,6× a 3,7× maiores que gRPC (Protobuf, ~27,2 KB)**, em função da verbosidade das tags XML com namespace repetidas para cada item.
   - **gRPC (~27,2 KB)** atingiu o **menor tráfego médio** tanto em `read` quanto em `mixed` graças à codificação binária compacta sem repetição de nomes de campo, superando inclusive a seleção de campos do **GraphQL (~30,4–32,5 KB em JSON)** e o JSON completo do **REST (~39,1–39,6 KB)**.
2. **Desempenho sob Payloads Grandes e Alta Concorrência (`read` e `mixed`):**
   - **gRPC liderou nas duas linguagens** sob 200 usuários em `large / read`: **1,98 ms** (p95 **4,0 ms**) em Java e **3,19 ms** (p95 **8,0 ms**) em Python, beneficiado por HTTP/2 multiplexado e Protobuf binário.
   - Em **Java** (Tomcat/Netty multi-thread), todas as tecnologias escalaram até **~262–268 req/s** no `read` e **~288–291 req/s** no `mixed`, mantendo a latência média abaixo de **7,2 ms** no `read` e abaixo de **9,6 ms** no `mixed` — sem degradação relevante por contenção de *locks*.
   - Em **Python** (`uvicorn` em processo único), payloads maiores expuseram o custo de serialização em CPU: em `large / read` a 200 usuários, **REST** manteve **31,38 ms** (`255,4 req/s`), enquanto **SOAP** atingiu **460,34 ms** (p95 de `940 ms`, `109,2 req/s`) e **GraphQL (Strawberry)** chegou a **1.259,11 ms** (p95 de `2.200 ms`, `73,8 req/s`).
3. **Consultas Aninhadas e *Under-fetching* (`large / nested`):**
   - Para recuperar `usuário → 10 playlists → 100 músicas/playlist`, **GraphQL resolveu tudo em 1 única requisição por ciclo** (`8,45 ms` médios no Java, `7.844` requisições totais para entregar 1.000 músicas/ciclo), enquanto REST, SOAP e gRPC precisaram de **12 chamadas encadeadas por ciclo** (`20.160` a `33.072` requisições totais).
   - O efeito em cascata das 12 chamadas sequenciais elevou a latência individual do **REST** para `96,14 ms` (Java) e `113,81 ms` (Python) e do **SOAP** para `122,59 ms` (Java) e `154,23 ms` (Python), enquanto o **gRPC** absorveu as `33.072` RPCs no Java em **0,97 ms médios** (`945,3 req/s`) via HTTP/2 multiplexado. No **Python GraphQL**, porém, resolver 1.000 objetos `MusicaType` por requisição em processo único saturou a CPU (`1.742,63 ms` médios, `47,3 req/s`).
4. **Estabilidade de Conexões (`0,0%` de falhas):**
   - Todas as **726.005 requisições** distribuídas nas **96 baterias** — inclusive nas cargas mais pesadas com 200 usuários simultâneos — encerraram com **0% de falha**.
