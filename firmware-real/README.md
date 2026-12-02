> **FALLBACK OFFLINE / HISTÓRICO.** A caixa física premiada na ExpoTech 2026/2 usa **Bluetooth BLE e sincronização com o dashboard**: [firmware atual](../bluetooth-test/lifebox-ble-full/lifebox-ble-full.ino) e [manual BLE](../bluetooth-test/README.md). Este diretório preserva o código anterior, sem Bluetooth, para recuperação ou demonstração isolada. Não confunda com o firmware atual da apresentação.

# LifeBox — protótipo físico offline (ExpoTech 2026.2)

Esta pasta reúne o firmware **offline original** do ESP32 real, preservado como alternativa de recuperação. A apresentação atual usa BLE v2 no diretório [`../bluetooth-test/`](../bluetooth-test/README.md). O Wokwi segue disponível em [`../firmware/`](../firmware/README.md).

 > **Limitação deste sketch offline:** ele **não usa BLE nem Wi-Fi**, e não envia dados ao dashboard/Render/Aiven. A **versão BLE atual** conecta-se localmente ao navegador, sem enviar leituras ao servidor. Os dois potenciômetros **simulam** temperatura e impacto: não existem sensores calibrados de temperatura ou aceleração na montagem. O projeto não é equipamento médico.

## O que aparece no OLED (128 × 64)

Ao energizar, uma abertura curta mostra **LIFEBOX — SMART ORGAN TRANSPORT**. Em seguida, o painel exibe:

```text
LIFEBOX
ÓRGÃO: CORAÇÃO
TEMP: 6.2°C
FAIXA: 4°C A 8°C
IMPACTO: 1.4g
CENÁRIO: NORMAL
```

Os números acima são exemplos, não medições reais. A escrita acentuada usa caracteres CP437 (`Ç`, `°`) e acentos desenhados em pixels, pois a fonte padrão do Adafruit GFX não apresenta UTF-8 diretamente.

## Controles e regras

- **Potenciômetro B10K de temperatura:** terminal central no **GPIO34**; simula de **−2°C a 14°C**.
- **Potenciômetro B10K de impacto:** terminal central no **GPIO35**; simula de **0g a 6g**.
- **OLED SSD1306 I²C:** SDA no **GPIO21**, SCL no **GPIO22**, alimentação compatível no **3V3/GND**.
- **LED verde:** **GPIO25**, com resistor de **220Ω** em série; representa condição normal durante transporte.
- **LED vermelho:** **GPIO26**, com resistor de **220Ω** em série; representa alerta.
- **Buzzer passivo de baixa corrente:** **GPIO27**, tom PWM de **2.000 Hz** contínuo durante alerta; confirmar adequação elétrica e corrente antes da montagem.
- **Botão BOOT existente na placa:** **GPIO0**; manter pressionado por 2 segundos para pausar/retomar o transporte.

Os terminais **externos** de cada B10K vão ao **3V3 e GND**; o terminal **central** vai ao respectivo GPIO ADC. **Nunca ligue 5 V aos GPIOs, ao pino 3V3 ou às entradas dos potenciômetros**. Desconecte USB/energia antes de alterar ligações. O buzzer não deve consumir corrente acima do suportado pelo GPIO; utilize driver/transistor apropriado se necessário. Um buzzer de 5 V não deve ser ligado diretamente ao GPIO.

O firmware possui `INVERTER_TEMP` e `INVERTER_IMPACTO`, inicialmente `true` para a montagem utilizada nos testes. Se algum knob diminuir ao girar para a direita, altere **somente a chave correspondente** para `false`, sem inverter fios.

### Faixas acadêmicas e atuadores

Perfil fixo do protótipo: **coração**. A faixa demonstrativa é **4°C a 8°C, inclusive**, e impacto crítico é **≥ 3,5g**.

```text
ALERTA = TRANSPORTE_ATIVO AND (TEMP_CRITICA OR IMPACTO_CRITICO)
```

- **NORMAL + transporte ativo:** LED verde aceso; vermelho e buzzer desligados.
- **ALERTA + transporte ativo:** LED vermelho aceso, verde apagado e buzzer passivo emitindo tom contínuo de 2 kHz. O PWM só muda quando o estado do alerta muda, evitando reiniciar o tom a cada loop.
- **Transporte pausado:** ambos os LEDs e buzzer desligados; o OLED indica `AGUARDANDO`.

**Neste firmware offline antigo**, o transporte demonstrativo **começa ativo** ao ligar a placa; o BLE v2 atual inicia pausado. Mantenha BOOT pressionado por 2 segundos para pausar ou retomar; não segure BOOT enquanto estiver ligando o ESP32.

## Como compilar

1. Abra [`sketch.ino`](sketch.ino) na **Arduino IDE**, selecionando a placa correta (nos testes, ESP32 Dev Module) e a porta USB.
2. Instale **ESP32 by Espressif Systems** (core 3.x), **Adafruit GFX Library** e **Adafruit SSD1306**.
3. Compile e envie. O firmware **não ativa Wi-Fi**.
4. Confira a tela de abertura, temperatura e impacto aumentando ao girar os controles no sentido desejado.
5. Com temperatura entre 4°C e 8°C e impacto abaixo de 3,5g, teste o LED verde. Saia da faixa ou aumente o impacto: devem ligar o LED vermelho e o buzzer.
6. Teste a alimentação final e a montagem da caixa, sem componentes metálicos soltos ou umidade junto à eletrônica.

**Situação em 26/11/2026:** o buzzer passivo e o acento de “CENÁRIO” foram ajustados conforme os testes na placa relatados durante a montagem. Os testes automatizados verificam a estrutura do firmware, mas não substituem um teste final da caixa completa. Não confundir com a integração Wokwi já validada.

## Apresentação ao público

Para demonstrar **este firmware antigo (offline)** como alternativa, apresente-o separadamente do dashboard e diga:

> “Este é o modo offline de recuperação. Os potenciômetros simulam temperatura e impacto e os alertas são locais. A versão principal com Bluetooth permite também visualizar as leituras no dashboard.”

Não apresente o protótipo como refrigerador funcional, medidor clínico nem equipamento de transporte de órgãos pronto para uso.
