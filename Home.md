# Bem-vindo à Wiki do Projeto CoreHub!

Esta wiki serve como a documentação central para o **CoreHub**, o cérebro do nosso sistema de automação. Aqui você encontrará detalhes sobre a arquitetura do projeto, a lógica de controle e as ferramentas de simulação utilizadas durante o desenvolvimento.

## 🚀 O Projeto CoreHub

### Objetivo Principal

O **CoreHub** é uma central de automação e controle desenvolvida no microcontrolador iMCP HTNB32L. Sua principal responsabilidade é receber dados de diversos sensores espalhados por um ambiente via MQTT, processar essas informações com base em regras pré-definidas e enviar comandos para atuadores, criando um ecossistema inteligente e responsivo.

### Lógica de Controle

O CoreHub implementa as seguintes lógicas de automação:

1.  **Alarme de Porta Aberta:**
    * **Monitora**: O estado da porta (`OPEN`/`CLOSED`) enviado pelo dispositivo `SmartDoor`.
    * **Regra**: Se a porta permanecer aberta por um tempo pré-determinado (ex: 60 segundos), o CoreHub age.
    * **Ação**: Publica o comando `"ON"` para o tópico do buzzer do `SmartDoor`, acionando um alarme sonoro.

2.  **Controle de Climatização (Ar-Condicionado):**
    * **Monitora**: A temperatura ambiente enviada por um ou mais dispositivos `SenseClima`.
    * **Regra**:
        * Se a temperatura ultrapassar um limite superior (ex: 28°C), o ar-condicionado deve ser ligado.
        * Se a temperatura cair abaixo de um limite inferior (ex: 24°C), o ar-condicionado deve ser desligado.
    * **Ação**: Publica os comandos `"ON"` ou `"OFF"` para o tópico de energia do `AirControl` correspondente.

---

## 🛠️ Ambiente de Simulação

Para facilitar o desenvolvimento e os testes da lógica embarcada no CoreHub, foi criado um conjunto de simuladores em Python. Cada script simula o comportamento de um dispositivo de hardware, permitindo que o CoreHub seja desenvolvido e validado sem a necessidade dos dispositivos físicos.

### Broker MQTT

Todos os simuladores e o CoreHub se conectam ao mesmo broker para comunicação:
* **Endereço (IP)**: `131.255.82.115`
* **Porta**: `1883`

---

### 1. SmartDoor Simulator
Simula o dispositivo que monitora o acesso e a iluminação de uma sala.

* **Propósito**: Enviar o estado da porta (`OPEN`/`CLOSED`) e da luz (`ON`/`OFF`). Receber comandos para o buzzer.
* **Tópicos Publicados**:
    * `hana/<ambiente>/smartdoor/door`
    * `hana/<ambiente>/smartdoor/light`
* **Tópicos Assinados**:
    * `hana/<ambiente>/smartdoor/buzzer`
* **Lógica de Simulação**: As mudanças de estado da porta e da luz ocorrem em intervalos de tempo realistas e independentes para simular o uso normal de uma sala.
* **Como Executar**:
    ```bash
    python smartdoor_simulator.py --ambiente <nome_do_ambiente>
    ```

### 2. SenseClima Simulator
Simula um ou mais sensores de temperatura e umidade.

* **Propósito**: Enviar periodicamente dados de telemetria ambiental.
* **Tópicos Publicados**:
    * `hana/<ambiente>/senseclima/<board_id>/temperature`
    * `hana/<ambiente>/senseclima/<board_id>/humidity`
* **Tópicos Assinados**:
    * `hana/<ambiente>/senseclima/<board_id>/interval` (para ajuste remoto da frequência de publicação).
* **Lógica de Simulação**: O script implementa uma **curva de temperatura e umidade diária**, simulando a variação térmica ao longo de um ciclo de 24 horas. O tempo da simulação é acelerado para permitir a observação de um dia inteiro em poucos segundos/minutos.
* **Como Executar**:
    ```bash
    python senseclima_simulator_dinamico.py --ambiente <nome_do_ambiente> --boards <id_placa_1> <id_placa_2>
    ```

### 3. AirControl Simulator
Simula um ou mais controladores de ar-condicionado que recebem comandos via MQTT.

* **Propósito**: Atuar como um "atuador" virtual, respondendo a comandos para ligar/desligar e ajustar a temperatura.
* **Tópicos Assinados**:
    * `hana/<ambiente>/aircontrol/<equipamento_id>/power`
    * `hana/<ambiente>/aircontrol/<equipamento_id>/temperature`
* **Lógica de Simulação**: Este simulador é puramente reativo. Ele não publica dados, apenas ouve os tópicos de comando e exibe no console o estado atual de cada unidade de ar-condicionado simulada.
* **Como Executar**:
    ```bash
    python aircontrol_simulator.py --ambiente <nome_do_ambiente> --equipamentos <id_ac_1> <id_ac_2>
    ```
