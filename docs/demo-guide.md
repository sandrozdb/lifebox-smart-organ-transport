# Guia da demonstração premiada — LifeBox (ExpoTech 2026/2)

**Resultado:** 1º lugar na categoria **Interface** da ExpoTech & Engineering 2026/2 da UniFECAF, em **28/11/2026**. O roteiro atual usa a **caixa física via Bluetooth BLE**, além do dashboard. O roteiro antigo, com caixa totalmente offline, não descreve mais a demonstração principal.

## Preparação

- Abra o [dashboard](https://lifebox-expotech.onrender.com) em **Chrome ou Edge**, com Bluetooth ligado. Confirme que o [health check](https://lifebox-expotech.onrender.com/api/health) responde.
- Ligue a caixa com fonte USB estável. Confirme o OLED e os potenciômetros. O sketch completo da apresentação é [BLE v2](../bluetooth-test/lifebox-ble-full/lifebox-ble-full.ino).
- **Reinicie a simulação antes de apresentar.** Confirme `PREPARADO`, mapa em 0% e novo cenário. F5 não substitui a ação **Reiniciar**.
- Tenha o [Wokwi](https://wokwi.com/projects/473749722940837889) e as [evidências](evidencias/README.md) disponíveis para contingência.

## Introdução sugerida (40 a 50 segundos)

> Quando um órgão é disponibilizado para transplante, cada minuto importa. Não basta transportar de um hospital para outro: é preciso considerar conservação, tempo de isquemia, impactos e imprevistos de percurso. O **LifeBox — Smart Organ Transport** é um protótipo acadêmico que reúne monitoramento, alertas e Pesquisa Operacional para apoiar decisões. Agora vou mostrar como a caixa física e o dashboard funcionam em conjunto.

## Demonstração principal — fonte ESP32 FÍSICO

1. **Apresente a caixa:** OLED, dois controles, acabamento preto e vermelho, LEDs e buzzer no interior. Os valores de temperatura e impacto são **simulados pelos potenciômetros**.
2. Em **FONTE**, selecione **ESP32 FÍSICO**. No planejamento, clique **Conectar ESP32 físico** e selecione **LifeBox BLE** na janela do navegador.
3. Escolha um **órgão** e um **cenário** no Planejamento Inteligente. Mostre o OLED atualizando o nome e a faixa térmica correspondente.
4. Informe a isquemia já consumida e clique **CALCULAR PLANO ÓTIMO**. Explique percurso, modal, margem e restrições do planejamento.
5. Clique **INICIAR TRANSPORTE**. O navegador envia `START` por BLE e aguarda confirmação física; o servidor então inicia o **percurso simulado** no mapa.
6. Gire o potenciômetro de temperatura para fora da faixa e depois o de impacto acima de **3,5 g simulado**. Mostre os cards vermelhos, OLED, LED de alerta e buzzer. Pausar o transporte desliga os atuadores.
7. Provoque uma **condição logística** que recomende reotimização. **Somente o mapa congela; a isquemia continua aumentando e o ESP32 físico continua monitorando.** Aplique um novo plano e mostre a retomada da rota.
8. Ao finalizar, destaque o resumo. Para nova apresentação, use **Reiniciar** para zerar a execução.

## O que é físico e o que é simulado

| Fonte         | Telemetria                                                                               | Trajeto                                                                             |
| ------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| SIMULADOR     | Gerada pelo software                                                                     | Simulação logística                                                                 |
| ESP32 / WOKWI | Sensores virtuais via HTTPS ao Render/Aiven                                              | GPS virtual/Wokwi e simulação                                                       |
| ESP32 FÍSICO  | Temperatura/impacto simulados com potenciômetros, sincronizados ao navegador via **BLE** | Posição, mapa e isquemia do **motor de simulação logística online**, sem GPS físico |

No modo físico, **umidade, bateria e sinal** são mostrados como **SIMULADO**. O BLE não transmite dados ao banco ou à API; o navegador recebe as leituras localmente e envia apenas comandos de simulação logística para o servidor.

A caixa física usa **um sketch diferente do Wokwi**. O firmware local permanece funcional sem internet ou Bluetooth. A reotimização não manda pausa ao ESP32: só o percurso para. O relógio de isquemia é **acelerado e acadêmico**, nunca um cronômetro clínico.

## Plano B

- Sem BLE: mantenha a caixa demonstrando localmente e use a fonte **SIMULADOR** no dashboard; não afirme que estão sincronizados.
- Sem Render/Wokwi: mostre o OLED, os atuadores e as [capturas de evidência](evidencias/README.md).
- Se o estado ficar antigo, utilize **Reiniciar**; atualizar a página não reseta o servidor.
- Se o firmware BLE tiver problemas de alimentação, use o [sketch offline preservado](../firmware-real/README.md).

## Encerramento sugerido

> O LifeBox integra hardware, software, lógica digital e planejamento logístico. O projeto demonstra decisões e alertas em um protótipo acadêmico, não a conservação clínica real de órgãos.

**Vídeo pitch:** https://youtu.be/vHY02qPTlms

**Limitação:** não é dispositivo médico certificado; os sinais e o percurso da demonstração não representam monitoramento clínico real.
