# 📊 Sistema de Consulta e Visualização de Emissões GEE - Brasil

Um sistema interativo em linha de comando (CLI) construído em Python para extração, transformação, carga (ETL) e visualização gráfica de dados das emissões de Gases de Efeito Estufa (GEE) nos estados brasileiros.

Os dados utilizados neste projeto são provenientes do **SEEG** (Sistema de Estimativas de Emissões e Remoções de Gases de Efeito Estufa).

## 🚀 Funcionalidades

- **📥 Automação de Dados:** Download inteligente e automático da base de dados Excel direto do repositório remoto, com simulação de User-Agent para contornar bloqueios (Erro 403).
- **🔄 Pipeline ETL Otimizado:** Processamento de dados estruturado usando `pandas`, incluindo transformação de colunas (Wide-to-Long via `melt`), limpeza de valores nulos e tipagem categórica para economia de RAM.
- **🖥️ Interface Interativa:** Menu intuitivo via terminal permitindo consultas detalhadas filtradas por Estado, Setor, Atividade Econômica e tipo de Gás.
- **✨ Experiência do Usuário (UX) e BI:** Formatação automática de números colossais para o padrão brasileiro (pontos para milhares, vírgulas para decimais) e escalonamento de grandezas para "Milhões" para reduzir a carga cognitiva.
- **📈 Visualização Gráfica Avançada:** Geração de gráficos de linha com `matplotlib` e `seaborn`, indicando automaticamente tendências de evolução, linhas de média e pontos de pico das emissões totais e por atividades.

## 🛠️ Tecnologias Utilizadas

- **Python 3.12+**
- **Pandas 2.0+** (Manipulação e Análise de Dados)
- **Matplotlib & Seaborn** (Criação de Gráficos Analíticos)
- **urllib** (Requisições HTTP seguras)
- **winreg & pathlib** (Gerenciamento cross-platform de diretórios locais)

## ⚙️ Como Instalar e Executar

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/MARINALDOSOUZA/analise-emissoes-gee-brasil.git
   cd analise-emissoes-gee-brasil
   ```

2. **Crie um ambiente virtual (Opcional, mas recomendado):**
   ```bash
   python -m venv venv
   # No Windows:
   venv\Scripts\activate
   # No Linux/Mac:
   source venv/bin/activate
   ```

3. **Instale as dependências necessárias:**
   O projeto requer as seguintes bibliotecas para funcionar corretamente:
   ```bash
   pip install pandas matplotlib seaborn openpyxl
   ```
   *(Nota: O pacote `openpyxl` é necessário para que o pandas consiga ler arquivos `.xlsx`).*

4. **Execute o sistema:**
   ```bash
   python main.py
   ```
   *(Substitua `main.py` pelo nome do arquivo principal do seu script, caso seja diferente).*

## 📂 Estrutura de Arquivos Gerada

Ao rodar o programa pela primeira vez, ele criará automaticamente uma área de trabalho segura no seu computador (geralmente na Área de Trabalho/Desktop) para evitar bagunçar os arquivos originais do projeto:

```text
Desktop/
└── Python_df/
    ├── SEEG10_GERAL-BR.xlsx         # Planilha original baixada
    └── dados_transformados_melt.csv # Arquivo de cache rápido gerado pelo sistema
```

## 👨‍💻 Autor

Desenvolvido por **Marinaldo Souza** (marinaldosouza@gmail.com).

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
