# ⚡ Analisador-de-DHT — Smart Meter em ESP32 para análise de conteúdo harmônico e Distorção Harmônica Total

### C/C++ embarcado · Arduino · ESP32 · arduinoFFT · PZEM-004T · PSIM · DSP (FFT/DFT, MAF) · Excel Data Streamer · Qualidade de Energia Elétrica · IoT

![plataforma](https://img.shields.io/badge/plataforma-ESP32-4a5563) ![dom%C3%ADnio](https://img.shields.io/badge/dom%C3%ADnio-QEE%20%C2%B7%20DHT-2a78d6) ![licen%C3%A7a](https://img.shields.io/badge/licen%C3%A7a-n%C3%A3o%20definida-4a5563)

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada em Qualidade de Energia Elétrica**

Projeto de **Pesquisa e Desenvolvimento (P&D)** voltado ao monitoramento e análise da **Qualidade de Energia Elétrica (QEE)** em instalações elétricas residenciais.

A solução consiste em um **Smart Meter baseado em ESP32**, sensores de medição e circuito condicionador de sinais, com foco principal na análise de **conteúdo harmônico e Distorção Harmônica Total (DHT)**.

O projeto integra **eletrônica embarcada, aquisição de sinais, Processamento Digital de Sinais, IoT e análise de dados**, servindo como base experimental para estudos de qualidade de energia em instalações de baixa tensão.

---

## Descrição / Contexto

O sistema foi desenvolvido para realizar a aquisição de grandezas elétricas e possibilitar a análise do conteúdo harmônico presente nos sinais da rede.

O fluxo conceitual é:

```text
Rede Elétrica
      ↓
Sensores / Medição
      ↓
Circuito Condicionador
      ↓
ESP32
      ↓
Aquisição de Sinais
      ↓
Processamento Digital de Sinais
      ↓
Fourier / MAF / Análise Harmônica
      ↓
DHT / Indicadores de QEE
      ↓
Armazenamento / Visualização
```

O projeto utiliza uma abordagem experimental para avaliar a qualidade dos sinais adquiridos e desenvolver uma solução de monitoramento aplicável a instalações residenciais.

---

## 🎯 Objetivo

O projeto tem como objetivos:

- Desenvolver um Smart Meter baseado em ESP32;
- Monitorar parâmetros relacionados à Qualidade de Energia Elétrica;
- Analisar conteúdo harmônico dos sinais;
- Calcular e avaliar Distorção Harmônica Total;
- Desenvolver técnicas de aquisição e condicionamento de sinais;
- Aplicar Processamento Digital de Sinais;
- Avaliar estratégias de filtragem e processamento;
- Criar uma base experimental para futuras pesquisas em QEE.

---

## 🔬 Linha de Pesquisa e Desenvolvimento

Este projeto faz parte de uma linha de **pesquisa aplicada em Qualidade de Energia Elétrica**, explorando a utilização de sistemas embarcados e técnicas de processamento digital para monitoramento de sinais elétricos.

A pesquisa concentra-se especialmente em:

```text
Aquisição
   ↓
Condicionamento
   ↓
Processamento
   ↓
Extração de Características
   ↓
Análise Harmônica
   ↓
Indicadores de QEE
```

A arquitetura atual representa uma base experimental que pode ser expandida para metodologias de medição e análise mais completas.

---

## 🏗️ Arquitetura Conceitual

```text
                    ┌──────────────────────┐
                    │    Rede Elétrica     │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      Sensores        │
                    │     PZEM-004T        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Circuito Condicionador│
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │        ESP32          │
                    │    Data Acquisition   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │    DSP Processing     │
                    │   MAF / Fourier       │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Harmonic Analysis     │
                    │       DHT / QEE       │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Data / Visualization  │
                    └──────────────────────┘
```

---

## ⚙️ Funcionamento — Aquisição e Condicionamento de Sinais

O circuito foi desenvolvido considerando a necessidade de adequar os sinais provenientes da rede elétrica antes da aquisição pelo microcontrolador.

Foi utilizado um **circuito condicionador de sinais** como etapa intermediária entre a rede e o sistema de aquisição.

```text
Rede Elétrica
      ↓
Sensor
      ↓
Circuito Condicionador
      ↓
ADC / Aquisição
      ↓
ESP32
```

Essa etapa é importante para preparar os sinais para processamento e análise digital.

---

## Hardware

O projeto utiliza:

- **ESP32**;
- Sensores de medição;
- **PZEM-004T / PZEM-04T**;
- Circuito condicionador de sinais;
- Sistema de aquisição baseado em microcontrolador.

O circuito foi inicialmente avaliado e desenvolvido em ambiente de testes antes da implementação da configuração final com ESP32.

---

## 🧠 Modelagem — Processamento Digital de Sinais

O projeto utiliza técnicas de DSP para processamento dos sinais adquiridos.

#### Técnicas exploradas

- Média Móvel (MAF);
- Transformada de Fourier;
- Análise espectral;
- Filtragem e tratamento de sinais;
- Extração de conteúdo harmônico;
- Processamento digital para análise de QEE.

Fluxo:

```text
Sinal Adquirido
      ↓
Pré-processamento
      ↓
MAF / Filtragem
      ↓
Transformada de Fourier
      ↓
Espectro
      ↓
Componentes Harmônicas
      ↓
DHT
```

---

## Análise de Conteúdo Harmônico

A análise busca identificar a presença e a contribuição das componentes harmônicas presentes nos sinais elétricos.

O processamento permite explorar:

- Frequência fundamental;
- Componentes harmônicas;
- Amplitudes;
- Conteúdo espectral;
- Distorção Harmônica Total.

A análise do espectro é realizada a partir das informações adquiridas pelo sistema embarcado.

---

## Distorção Harmônica Total

A DHT é um dos principais indicadores analisados pelo projeto.

O objetivo é utilizar o conteúdo espectral obtido pela aquisição para avaliar a distorção presente no sinal elétrico.

```text
Sinal da Rede
      ↓
Aquisição
      ↓
FFT
      ↓
Harmônicas
      ↓
THD / DHT
```

A DHT é utilizada como indicador dentro da análise experimental de Qualidade de Energia Elétrica.

---

## 🧪 Desenvolvimento Experimental

O desenvolvimento foi realizado em etapas.

### 1. Base de Testes

Inicialmente foi construída uma base de testes para avaliar:

- Aquisição;
- Condicionamento;
- Comportamento dos sinais;
- Processamento.

### 2. Circuito Condicionador

Foi desenvolvido um circuito para tratar os sinais provenientes da rede elétrica antes da aquisição.

### 3. Implementação com ESP32

A configuração final utiliza o ESP32 associado ao circuito condicionador e aos sensores de medição.

### 4. Processamento

Os dados adquiridos são tratados e analisados por técnicas de processamento digital.

---

## Código Embarcado

O código final do sistema possui mecanismos adicionais voltados à estabilidade da aquisição e operação do microcontrolador.

Entre os recursos implementados estão:

- Controle do processo de aquisição com `analogRead`;
- Estratégias para evitar travamentos durante a coleta;
- Avisos relacionados à limpeza de memória;
- Melhorias no fluxo de aquisição;
- Tratamento das condições de execução do sistema.

O objetivo dessas melhorias é aumentar a estabilidade da coleta e a confiabilidade do processo experimental.

---

## 🛠️ Tecnologias — Software e Ferramentas

| Categoria | Tecnologia |
|---|---|
| Microcontrolador | **ESP32** |
| Sensores | **PZEM-004T / PZEM-04T** |
| Desenvolvimento embarcado | **Arduino** |
| Simulação / análise | **PSIM** |
| Processamento | **Fourier / MAF / DSP** |
| Visualização / dados | **Excel + Data Streamer** |
| Programação | C / C++ embarcado |

---

## 🖼️ Evidências

Capturas e fotos versionadas no repositório (legendas a partir do nome do arquivo):

<p align="center"><a href="Circuito%20F%C3%ADsico.jpeg"><img src="Circuito%20F%C3%ADsico.jpeg" width="560" alt="Circuito físico"></a><br><sub>Circuito físico</sub></p>
<p align="center"><a href="circuito%202.PNG"><img src="circuito%202.PNG" width="560" alt="Circuito (captura 2)"></a><br><sub>Circuito (captura 2)</sub></p>
<p align="center"><a href="Monitor%20Serial.PNG"><img src="Monitor%20Serial.PNG" width="560" alt="Saída no Monitor Serial"></a><br><sub>Saída no Monitor Serial</sub></p>
<p align="center"><a href="THD.PNG"><img src="THD.PNG" width="560" alt="Cálculo de THD/DHT"></a><br><sub>Cálculo de THD/DHT</sub></p>
<p align="center"><a href="THD%20com%20tens%C3%A3o%20aplicada.PNG"><img src="THD%20com%20tens%C3%A3o%20aplicada.PNG" width="560" alt="THD com tensão aplicada"></a><br><sub>THD com tensão aplicada</sub></p>
<p align="center"><a href="thd%20sem%20tens%C3%A3o%20aplicada.PNG"><img src="thd%20sem%20tens%C3%A3o%20aplicada.PNG" width="560" alt="THD sem tensão aplicada"></a><br><sub>THD sem tensão aplicada</sub></p>
<p align="center"><a href="THD%20com%20tomada%20reconectada.PNG"><img src="THD%20com%20tomada%20reconectada.PNG" width="560" alt="THD com tomada reconectada"></a><br><sub>THD com tomada reconectada</sub></p>

---

## 🚀 Aplicações

O projeto possui potencial para aplicações experimentais em:

#### Monitoramento Residencial

Avaliação de características da rede elétrica em instalações residenciais.

#### Qualidade de Energia

Análise de distorções e conteúdo harmônico.

#### Smart Metering

Desenvolvimento de medidores inteligentes com processamento local.

#### Edge Computing

Processamento das informações diretamente no microcontrolador.

#### Pesquisa em QEE

Utilização como plataforma experimental para estudos de qualidade de energia.

---

## 🎓 O que este projeto demonstra

- Sistemas embarcados;
- ESP32;
- IoT;
- Smart Metering;
- Aquisição de sinais;
- Circuitos condicionadores;
- Processamento Digital de Sinais;
- Transformada de Fourier;
- Média Móvel;
- Análise Harmônica;
- Distorção Harmônica Total;
- Qualidade de Energia Elétrica;
- Análise de sinais elétricos;
- Programação embarcada;
- Integração hardware + software;
- Pesquisa aplicada em engenharia elétrica.

---

## 🗺️ Roadmap de Pesquisa

```text
Atual
│
├── ESP32
├── PZEM-004T
├── Circuito Condicionador
├── Aquisição
├── DSP
├── Fourier
└── DHT
     │
     ▼
Próxima evolução
│
├── Padronização da aquisição
├── Calibração
├── Maior precisão
├── Normas IEC
├── PRODIST Módulo 5
├── PRODIST Módulo 8
└── Monitoramento contínuo
```

---

## 🔮 Próximos Passos — Considerações para Projetos Futuros

Uma das linhas de evolução previstas é a utilização de metodologias de medição e coleta alinhadas a requisitos de qualidade de energia e normas técnicas.

Entre as possibilidades:

- Aplicação do **PRODIST Módulo 5**;
- Padronização da coleta de dados;
- Adequação aos critérios do **PRODIST Módulo 8**;
- Avaliação de requisitos das normas IEC aplicáveis;
- Melhorias no sistema de calibração;
- Maior precisão da aquisição;
- Ampliação da análise harmônica;
- Monitoramento contínuo;
- Armazenamento estruturado dos dados;
- Processamento de sinais em edge;
- Expansão da plataforma para estudos mais abrangentes de QEE.

---

## ▶️ Como rodar

Não há script de build: os experimentos são sketches Arduino independentes. Passos usados para reproduzir (não verificados nesta revisão):

1. Abrir o sketch desejado na Arduino IDE com suporte à placa ESP32 instalado.
2. Instalar a biblioteca `arduinoFFT` (usada por `codigo completo.ino`, `dht real.ino`, `fft01..03.ino`, `teste 1/2.ino`).
3. Montar o circuito condicionador e os sensores descritos em Hardware e gravar o firmware.
4. Abrir o Monitor Serial na taxa definida em `Serial.begin(...)` de cada sketch (9600, 115200 ou 250000).

O arquivo `Codigo Psim com MAF.txt` / `codigo c.txt` contém o código do bloco C usado na simulação no PSIM.

---

## 📁 Estrutura do repositório

```text
Analisador-de-DHT/
├── codigo completo.ino / .txt     # código final de aquisição + FFT (arduinoFFT)
├── dht real.ino                   # cálculo de DHT sobre sinal real
├── DHT_SEM_REDE_1_2.ino           # DHT sobre sinal de teste (sem rede)
├── THD.ino                        # cálculo de THD por harmônicas
├── fft01.ino · fft02.ino · fft03.ino · fft_creations.ino · Quick_FFT.ino · easyfft.ino   # experimentos de FFT
├── teste 1.ino · teste 2.ino      # testes de aquisição
├── MAF_RMS*.txt                   # filtro de média móvel (MAF) e RMS
├── dft.txt · calculo da dft.txt · 1.txt · 2.txt · Código Base.txt   # rascunhos de DFT/DSP em C
├── Codigo Psim com MAF.txt · codigo c.txt   # bloco C para simulação no PSIM
├── *.PNG · Circuito Físico.jpeg   # capturas de THD, Monitor Serial e circuito
└── README.md
```

---

## ⚠️ Limitações

- O sistema atual possui caráter experimental e de pesquisa;
- A arquitetura de medição depende das características dos sensores e do circuito condicionador;
- A precisão final depende das condições de aquisição e calibração;
- A implementação atual representa uma plataforma de pesquisa e não um instrumento de medição certificado;
- A aplicação de critérios normativos completos exige uma metodologia de aquisição e validação compatível com os requisitos específicos da norma considerada.

---

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

O projeto encontra-se estruturado como uma plataforma de **Pesquisa e Desenvolvimento em Qualidade de Energia Elétrica**, com foco em:

- ✅ Smart Meter baseado em ESP32;
- ✅ Sensores PZEM;
- ✅ Circuito condicionador;
- ✅ Aquisição de sinais;
- ✅ Processamento Digital de Sinais;
- ✅ Média Móvel;
- ✅ Transformada de Fourier;
- ✅ Análise de conteúdo harmônico;
- ✅ Distorção Harmônica Total;
- ✅ Desenvolvimento de código embarcado;
- ✅ Testes com Arduino;
- ✅ Análises com PSIM;
- ✅ Visualização e coleta de dados;
- ✅ Base para evolução metodológica e normativa.

O projeto permanece como uma base experimental para **pesquisa aplicada em QEE, smart metering, processamento de sinais e sistemas embarcados**, com evolução planejada para metodologias de coleta e análise alinhadas a requisitos normativos.

---

## Contexto / Observações

Projeto experimental de pesquisa aplicada em QEE. As medições são de bancada; a plataforma não é um instrumento de medição certificado e a adequação a PRODIST/IEC está listada como evolução futura.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

Sem licença definida no repositório; todos os direitos reservados ao autor.
