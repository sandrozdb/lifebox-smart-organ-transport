# LifeBox — notas da entrega premiada 2026/2

**Resultado:** 1º lugar, categoria Interface, ExpoTech & Engineering 2026/2 da UniFECAF (28/11/2026).

Estas notas documentam a **evolução do projeto após a release histórica `v1.0.0` de setembro de 2026**. Elas não constituem uma nova release/tarefa GitHub publicada automaticamente.

## Evolução entregue

- Três fontes de dados no dashboard: simulador, ESP32 virtual/Wokwi e ESP32 físico via Bluetooth BLE.
- Caixa física construída e identificada com OLED SSD1306, dois potenciômetros, LEDs e buzzer.
- Firmware BLE v2: envio de temperatura/impacto local, seleção de seis órgãos, comando remoto do transporte e confirmação do estado.
- Lógica de alarme `ATIVO AND (TEMP_CRITICA OR IMPACTO_CRITICO)`, impacto simulado crítico a partir de 3,5 g.
- Mesmo conjunto visual de botões de transporte nas três fontes.
- Percurso físico: mapa baseado em simulação logística no servidor, sincronizado aos comandos de transporte enviados ao ESP32.
- Reotimização: mapa fica parado e a isquemia simulada continua aumentando; monitoramento da caixa física permanece ativo.
- Destaque visual vermelho para cartões de temperatura/impacto críticos.
- Roteiro e documentação de hardware atualizados para a versão premiada.

## Limites de demonstração

- ESP32 físico **não envia leituras BLE ao Render ou Aiven**.
- GPS, rota, tempo acelerado de isquemia e métricas de umidade/bateria/sinal, no modo físico, são simulações.
- Sem sensores clínicos calibrados ou certificação médica.
- Firmware offline anterior preservado em `firmware-real/`.
- As fotos da caixa final e da premiação foram apresentadas na conversa, mas **não estão anexadas como arquivos de imagem versionados no GitHub**.

## Acesso

- [Dashboard](https://lifebox-expotech.onrender.com)
- [Firmware da caixa](../bluetooth-test/README.md)
- [Guia da apresentação](demo-guide.md)
- [Evidências acadêmicas](evidencias/README.md)
- [CI](https://github.com/sandrozdb/lifebox-smart-organ-transport/actions)
