# Otimização de Frequências de Ônibus

Este projeto implementa um sistema de otimização multi-objetivo para determinar as frequências ideais de linhas de ônibus em sistemas de transporte público, utilizando dados GTFS (General Transit Feed Specification) e algoritmos evolucionários.

## Descrição

O projeto visa minimizar três objetivos conflitantes:
- **Custo Social**: Tempo de espera e penalidades por transferências
- **Emissões de CO₂**: Impacto ambiental dos veículos
- **Custo Operacional**: Custos de operação dos ônibus

São implementados dois algoritmos principais:
- Algoritmo exato para instâncias pequenas
- NSGA-II (Non-dominated Sorting Genetic Algorithm II) para otimização multi-objetivo

## Funcionalidades

- Processamento de dados GTFS para extração de informações de rotas e horários
- Geração de instâncias de otimização baseadas em matrizes OD (Origem-Destino)
- Otimização multi-objetivo usando NSGA-II
- Comparação de resultados entre algoritmos
- Geração de relatórios detalhados e visualizações

## Estrutura do Projeto

```
├── BusFrequencyOtimizacao.ipynb    # Notebook principal com processamento GTFS e otimização
├── codigoExato.py                  # Implementação do algoritmo exato
├── nsgafast.py                     # Implementação NSGA-II compatível
├── comparison.py                   # Script para comparação de resultados
├── gtfs/                           # Dados GTFS de entrada
│   ├── agency.txt
│   ├── routes.txt
│   ├── stops.txt
│   ├── stop_times.txt
│   └── trips.txt
├── instancia_real/                 # Instância de teste processada
│   ├── edges.csv
│   ├── frequencies.csv
│   ├── lines.csv
│   ├── parameters.json
│   ├── transfers.csv
│   ├── algorithm2_results_corrigido/  # Resultados do algoritmo exato
│   └── nsga2_compatible_results/      # Resultados NSGA-II
├── comparison_results/             # Resultados da comparação
└── test_nsga2_automatic/           # Dados de teste
```

## Instalação

### Pré-requisitos

- Python 3.8+
- Bibliotecas necessárias:
  - pandas
  - numpy
  - geopandas
  - shapely
  - matplotlib
  - seaborn
  - scipy

### Instalação das Dependências

```bash
pip install pandas numpy geopandas shapely matplotlib seaborn scipy
```

Para geopandas no Linux, pode ser necessário instalar dependências do sistema:

```bash
sudo apt-get install libgdal-dev
pip install geopandas
```

## Uso

### 1. Preparação dos Dados

Coloque os arquivos GTFS na pasta `gtfs/` e execute o notebook `BusFrequencyOtimizacao.ipynb` para processar os dados e gerar a instância de otimização.

### 2. Execução do Algoritmo Exato

```python
python codigoExato.py
```

### 3. Execução do NSGA-II

```python
python nsgafast.py
```

### 4. Comparação de Resultados

```python
python comparison.py
```

## Dados de Entrada

### GTFS
- **agency.txt**: Informações das empresas operadoras
- **routes.txt**: Definição das rotas/linhas
- **stops.txt**: Localização dos pontos de parada
- **stop_times.txt**: Horários de chegada/partida
- **trips.txt**: Viagens associadas às rotas

### Parâmetros de Otimização
- Capacidade dos ônibus
- Fator de emissão de CO₂
- Custo por hora de ônibus
- Frota total disponível
- Limite de emissões
- Pesos para objetivos (espera, transferência, lotação)

## Resultados

Cada solução contém:
- **Alocação de ônibus** por linha e período
- **Frequências** calculadas
- **Resumo das linhas** com métricas
- **Validação** dos resultados

Os resultados são salvos em pastas estruturadas com:
- `solutions_summary.csv`: Resumo de todas as soluções
- `detailed_report.txt`: Relatório detalhado
- Pastas individuais por solução com arquivos CSV

## Visualizações

O script de comparação gera:
- Gráficos 3D dos pontos de Pareto
- Comparações de métricas entre algoritmos
- Distribuições de soluções
- Tabelas LaTeX para relatórios

## Contribuição

Para contribuir com o projeto:
1. Faça um fork do repositório
2. Crie uma branch para sua feature
3. Commit suas mudanças
4. Push para a branch
5. Abra um Pull Request

## Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

## Contato

Para dúvidas ou sugestões, entre em contato através das issues do repositório.