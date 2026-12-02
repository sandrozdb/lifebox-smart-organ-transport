# Integração IoT — ESP32 + Wokwi + Render + Aiven

## Status

**CONCLUÍDA E VALIDADA.** A LifeBox possui um dispositivo ESP32 executado no Wokwi Web, conectado pela internet ao backend público no Render e ao banco Aiven for MySQL.

- Wokwi: https://wokwi.com/projects/473749722940837889
- Backend público: https://lifebox-expotech.onrender.com
- Health check: https://lifebox-expotech.onrender.com/api/health
- Firmware: [`../firmware`](../firmware/README.md)

## Fluxo online do protótipo virtual (Wokwi)

```text
DHT22 ───────────────┐
MPU6050 ─────────────┤
GPS NEO-6M ──────────┤
Bateria/ADC ─────────┤
Wi-Fi/RSSI ──────────┤
                     ↓
               ESP32 / Wokwi
                     ↓ HTTPS
              Render / Express
              ↙             ↘
       Aiven MySQL        Dashboard
              ↑             ↓
              └──── regras / Física
                            ↓
                   digitalSignal
                            ↓
                  ESP32 LED/Buzzer/OLED
```

## Duas implementações independentes

- **ESP32 virtual / Wokwi:** envia dados por HTTPS ao Render/Aiven e recebe `digitalSignal`; é a fonte do modo IOT no dashboard da apresentação.
- **ESP32 físico / caixa:** usa firmware **BLE v2**, sem Wi-Fi, com dois potenciômetros para simular temperatura e impacto. O dashboard recebe a telemetria diretamente pelo **navegador com Web Bluetooth** e envia seleção do órgão e comandos de transporte. A lógica de alarme funciona localmente, mesmo sem conexão BLE; **nenhuma leitura física é enviada ao Render/Aiven**. O firmware offline original foi preservado.

## Sensores e dados

O firmware envia periodicamente:

- temperatura do DHT22;
- umidade do DHT22;
- aceleração X/Y/Z e impacto calculado a partir do MPU6050;
- latitude, longitude e velocidade do GPS NEO-6M customizado;
- bateria simulada via ADC;
- sinal baseado no RSSI do Wi-Fi;
- identificação do dispositivo e timestamp sincronizado via NTP.

O firmware não decide criticidade clínica, não escolhe rota e não calcula alertas. O backend continua sendo a fonte de verdade.

## Vínculo com a execução

O ESP32 não precisa conhecer nem enviar `execucao_id`. Quando uma leitura do ESP32 virtual chega ao backend, `telemetryService` consulta o transporte e associa a telemetria ao `execucao_atual_id` antes da persistência.

Isso permite que os endpoints de leituras, a Análise Física e o resumo final consultem exatamente a telemetria da execução corrente, sem misturar viagens anteriores do mesmo transporte.

O backend também sobrescreve qualquer tentativa de `executionId` enviada pelo cliente. O identificador da execução ativa é sempre decidido server-side.

## Modos IOT e DEMO

### IOT

No modo `IOT`:

- Temperatura, Impacto, Umidade, Bateria e Sinal vêm do ESP32/Wokwi;
- os botões que simulam condições da caixa ficam bloqueados;
- as Condições Logísticas permanecem disponíveis ao operador;
- a PO pode recomendar e aplicar uma nova rota sem alterar artificialmente a telemetria;
- o simulador de execução continua responsável pelo relógio, progresso logístico e snapshot da rota, mas não cria leituras ambientais artificiais.

### DEMO

No modo `DEMO`:

- o simulador gera a telemetria acadêmica;
- os cenários da caixa ficam disponíveis;
- as mesmas Condições Logísticas e o mesmo fluxo de reotimização continuam disponíveis.

Essa separação mantém o comportamento de apresentação sem misturar medições simuladas pelo Wokwi com eventos logísticos externos.

## Reotimização no modo IOT

A integração foi validada com o transporte em andamento e o ESP32 enviando telemetria. Eventos como `Trânsito intenso` e `Transporte terrestre indisponível` permanecem clicáveis no modo IOT e seguem o mesmo fluxo seguro do DEMO:

1. o operador ativa uma condição logística;
2. o backend recalcula a partir do estado atual;
3. uma recomendação é criada com `recommendationId`;
4. o dashboard apresenta o novo plano;
5. a aplicação só ocorre após confirmação explícita;
6. posição, histórico, tempo e isquemia já consumidos são preservados.

## Atuadores

O ESP32 consulta `/api/iot/status`. O backend responde com o estado operacional e `digitalSignal`.

O firmware apenas aplica:

- `digitalSignal.ledOn` → LED;
- `digitalSignal.buzzerOn` → buzzer;
- perfil do órgão e estado atual → OLED.

A regra digital permanece no backend:

```text
ALERTA = TRANSPORTE_ATIVO AND (TEMPERATURA_CRITICA OR IMPACTO_CRITICO)
```

## Endpoints IoT

- `GET /api/iot/status?deviceId=...` — estado consultado pelo ESP32.
- `PUT /api/iot/mode` — alterna `IOT` / `DEMO`.
- `PUT /api/iot/profile` — publica o perfil térmico ativo.
- `POST /api/telemetria` — recebe leitura física/simulada.

## Persistência no Aiven

As leituras aceitas são persistidas no Aiven for MySQL via TLS. O `execucao_id` permite isolar telemetria, alertas, Física e resumo final por viagem.

Credenciais do Aiven e certificado CA não ficam no GitHub. O Render recebe essas configurações por variáveis de ambiente.

## Validação automatizada

A baseline funcional final está no commit `1a2dbd7e85bdce0def0d02ff3b5b68257cb11fb2`, validado pela **CI #152** em 09/09/2026. Entre as regressões específicas cobertas estão:

- vínculo de telemetria IoT à execução ativa;
- rejeição de `executionId` arbitrário vindo do dispositivo;
- associação do dispositivo ao transporte configurado;
- dashboard priorizando o transporte associado no modo IOT;
- modo IOT sem telemetria artificial;
- disponibilidade das Condições Logísticas no modo IOT;
- preservação dos cenários da caixa como exclusivos do DEMO;
- fluxo E2E do dashboard em IOT.

O Playwright aprovou **5/5 fluxos E2E** na baseline final.

## Evidências visuais

O pacote final de IoT está concluído em [`evidencias/iot`](evidencias/iot/README.md), com **9/9 capturas**: dispositivo Wokwi, ESP32 online, telemetria, gráficos, Física, condição logística, reotimização, resumo final e atuadores.

## Limite do protótipo

A integração de **telemetria persistida no backend** corresponde ao **ESP32 virtual no Wokwi**. O **ESP32 físico** apresenta leituras locais de temperatura e impacto por BLE no dashboard; **não transmite leituras ao banco, à API nem aos gráficos históricos**. O mapa e a isquemia são gerados pelo motor de simulação logística no servidor, e umidade/bateria/sinal são claramente identificados como **SIMULADO**. A caixa física foi demonstrada na ExpoTech & Engineering 2026/2; não é equipamento médico calibrado ou certificado.

## Fluxo local da caixa física — Web Bluetooth BLE

```text
ESP32 físico (GPIO34 temperatura / GPIO35 impacto)
            ↕ BLE (notify + write)
Chrome ou Edge no notebook ↔ Dashboard LifeBox
                                  │
                                  └── Comandos de rota → Render / motor de PO
                                      (mapa e isquemia simulados)
```

O navegador recebe `temperatura,impacto,ativo,indiceOrgao,versao` do firmware BLE v2 e envia `START`, `PAUSE` e códigos dos seis órgãos. **Essas leituras não passam pela API nem são persistidas no banco.** O dashboard só mostra a fonte ESP32 físico conectada após confirmação por Bluetooth. O Wokwi continua separado, com sensores virtuais integrados à nuvem via HTTPS.

Durante a reotimização logística, o **mapa congela**, a **isquemia simulada continua aumentando**, e a **caixa física permanece ativa** e monitorando temperatura/impacto. Não existe GPS real na caixa, sensor clínico de temperatura ou acelerômetro físico calibrado.

Para os procedimentos atuais, consulte o [manual BLE](../bluetooth-test/README.md) e o [guia da apresentação](demo-guide.md).
