# 🏛️ Projetos de Arquitetura de Computadores (Logisim)

![Logisim](https://img.shields.io/badge/Logisim--evolution-v3.9.0-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAABG0lEQVQ4T6WT4S4EQRBFn0EFr+ILWJhZWAjY+AEEhY2VlYVE/ImFlZSFRUTFwMTGx/gC+AgsLCxMbGwixkxmz5yZqbtJp1v96lS9qiYyR//M+L4/kAh8sQkQyAZ/HgDYGz3cAlRiwA24BVBbxI8A17zYI4AasAJeQeADDqgBOuAZlJ2E9gKk8gHGALOAEbAExIY/Ah6B/x8xIM8GHgG5sADOAD2A2bNTPgT8APqBu0BtbwL61A8A34A/wMuJ+wW8gItSflQEfAHeAa+Bw0CG0B5oAflWAbB/AUaA14A/wEAXkLcLnAbg1A+Bz4A/wG1gIfAhMBNgG2AJ8AE4n8BfAR/AY+ApYJb+AXy5B8mAF2AAzIs4r4D/GgAAAABJRU5ErkJggg==)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

Este repositório contém a simulações de um processador desenvolvidos em grupo como parte dos estudos em Arquitetura de Computadores no curso de **Análise e Desenvolvimento de Sistemas da Fatec Rio Preto** e de um processador desenvolvido com estudos fora do escopo da aula.

Os projetos foram construídos utilizando o **Logisim-evolution**, um simulador gráfico de circuitos lógicos, permitindo a visualização e teste do caminho de dados, unidade de controle e execução de instruções.

## 📂 Os Projetos

Este repositório inclui dois processadores com arquiteturas distintas:

### 1. Processador Didático (6 bits) - `Processador.circ`

**Autores:** Arthur Rodrigues Santos, Cauê Dias Waitman Siqueira, Kevin Lucas Rocha Rolim, Victor Ulian Canheo.

Um processador simples de 6 bits projetado para demonstrar os conceitos fundamentais da arquitetura de computadores.

> **Objetivo:** O propósito foi desenvolver uma CPU de 6 bits funcional "a partir do zero", com base nos conceitos de Andrew S. Tanenbaum. Seu propósito é puramente educacional, focado na interação entre a Unidade de Controle microprogramada, a ULA e os Registradores básicos.

**Características:**
* **Arquitetura:** Baseada em Acumulador (com R0 sendo o registrador central) e controlada por microprogramação.
* **Tamanho da Palavra:** 6 bits.
* **Conjunto de Instruções (ISA):** Possui uma ISA customizada com 25 instruções, incluindo operadores lógicos (NAND, NOT), operadores matemáticos (ADD, SUB, SHL, SHR), logística de dados (MOV) e comunicação (IN, OUT, Mov Mar).
* **Componentes:** ULA com 4 operações (Soma, Buffer, NAND, Subtração), Shifter com 3 operações (LSL, LSR, Nenhuma), MBR (Memory Buffer Register), MAR (Memory Address Register), Banco de Registradores com 8 registradores, Latches para barramento A e B, AMUX (Multiplexador do barramento A), MIR (Memory Instruction Register), Banco MIR (ROM de microinstruções) e Incrementador.

**Programa**
* O programa escolhido e desenvolvido para o encerramento e comprovação da matéria foi um **conversor de Celsius para Fahrenheit**.
* Devido às limitações de 6 bits, a fórmula $F = (9/5) \times C + 32$ foi adaptada para **$F = 2C + 32$**. O programa lê um valor em Celsius (0-15), calcula o valor em Fahrenheit usando SHL (para $2 \times C$) e ADD (para $+32$), e exibe o resultado nos displays.

### 2. Processador de 32 bits - `Processador_32bits.circ`

Um processador de 32 bits mais complexo, projetado para simular uma arquitetura mais robusta e próxima das encontradas em sistemas reais.

> Este projeto ainda está em desenvolvimento.

**Características:**
* **Arquitetura:** [Ex: RISC, baseada em MIPS/RISC-V, etc.]
* **Tamanho da Palavra:** 32 bits
* **Pipeline:** [Ex: Não implementa pipeline ou Implementa um pipeline simples de 5 estágios (IF, ID, EX, MEM, WB).]
* **Conjunto de Instruções (ISA):** [Ex: Implementa instruções do tipo-R, tipo-I e tipo-J, cobrindo operações lógicas, aritméticas, de acesso à memória e desvios.]
* **Componentes:** [Ex: Banco de 32 registradores, ULA de 32 bits, Unidade de Controle, lógica de desvio, etc.]

## 🚀 Como Executar

Para abrir e simular os projetos, você precisará do **Logisim-evolution**.

1.  **Baixe o Logisim-evolution:**
    * Faça o download da versão mais recente (arquivo `.jar`) no [repositório oficial do GitHub](https://github.com/logisim-evolution/logisim-evolution/releases).
    * *Nota: O Logisim-evolution requer o Java JRE (Java Runtime Environment) instalado no seu computador (versão mais recente recomendada).*

2.  **Clone este repositório:**
    ```bash
    git clone [https://github.com/Kevin-Rolim/Processadores-Logisim.git](https://github.com/Kevin-Rolim/Processadores-Logisim.git)
    ```

3.  **Abra os arquivos:**
    * Execute o arquivo `logisim-evolution.jar`.
    * No Logisim, vá em `File > Open...` e selecione o arquivo `.circ` que deseja visualizar (`Processador.circ` ou `Processador_32bits.circ`).

4.  **Simule (Processador de 6 bits):**
    * O programa de conversão (Celsius para Fahrenheit) já está pré-carregado na ROM.
    * Ative os "Ticks" do clock indo em `Simulate` > `Ticks Enabled` (ou pressione `Ctrl+K`).
    * Insira um valor em Celsius (ex: `001111` para 15) no **Teclado Binário de 6 bits** (localizado à esquerda, no `main`).
    * O processador executará o programa em loop e exibirá o resultado em Fahrenheit (em hexadecimal) nos **Displays Hexadecimais** (localizados à esquerda). (Ex: 15°C resulta em 62, que é `3E` em hexadecimal).

## 🧠 Conceitos Abordados

O desenvolvimento destes projetos permitiu a aplicação prática e o aprofundamento nos seguintes conceitos de arquitetura de computadores:

* **Portas Lógicas:** A base de toda a construção (AND, OR, NOT, XOR).
* **Circuitos Combinacionais:** Multiplexadores (MUX), Decodificadores e a Unidade Lógica e Aritmética (ULA).
* **Circuitos Sequenciais:** Flip-Flops (para registradores), Latches e o Contador de Programa (Incrementador).
* **Caminho de Dados (Datapath):** O fluxo de dados entre registradores, ULA e memória.
* **Unidade de Controle:** O "cérebro" do processador, que decodifica instruções e gera os sinais de controle corretos (via MIR e Banco MIR).
* **Conjunto de Instruções (ISA):** A definição da interface entre o hardware e o software (os opcodes e formatos de instrução).
* **Ciclo de Busca-Decodificação-Execução:** O ciclo fundamental de operação da CPU (implementado em 4 tempos de clock).

## 🧑‍💻 Autor

* **Kevin Rolim**
* **LinkedIn:** [https://www.linkedin.com/in/kevin-rolim](https://www.linkedin.com/in/kevin-rolim)

## 📄 Licença e Propriedade

Este projeto é de autoria de **Kevin Lucas Rocha Rolim** e está disponibilizado ao público sob a **Licença MIT**.

### O que isso significa?
Esta é uma licença de software livre muito permissiva e padrão na indústria. Em termos simples, ela permite que qualquer pessoa (incluindo recrutadores, colegas ou empresas) possa:

* **Usar:** Executar e estudar o projeto livremente.
* **Modificar:** Adaptar o código, corrigir bugs ou adicionar novos recursos.
* **Distribuir:** Compartilhar cópias do projeto original ou de suas versões modificadas.
* **Uso Comercial:** Utilizar este código como parte de um software comercial.

A única condição é que o **aviso de copyright original** (informando a autoria) e o texto completo da licença sejam mantidos em todas as cópias ou partes substanciais do software.
