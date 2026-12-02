# LifeBox — ESP32 físico com Bluetooth BLE (versão apresentada)

**Versão da apresentação premiada:** a caixa física demonstrada na ExpoTech & Engineering 2026/2 usa o sketch completo [`lifebox-ble-full/lifebox-ble-full.ino`](lifebox-ble-full/lifebox-ble-full.ino) e sincroniza dados locais com o dashboard pelo Bluetooth BLE. O sketch em [`firmware-real/sketch.ino`](../firmware-real/sketch.ino) é um **fallback offline anterior**, preservado para recuperação. O teste BLE mínimo descrito no início é histórico.

## Objetivo

Verificar se o **ESP32 Dev Module** consegue transmitir **temperatura e impacto simulados** pelos dois potenciômetros B10K, **sem Wi-Fi**.

- GPIO34 → temperatura simulada de -2 °C a 14 °C
- GPIO35 → impacto simulado de 0 a 6 g
- Inversão dos controles mantida (`true`): valores aumentam ao girar para a direita na montagem anterior
- Transmissão BLE a cada 500 ms para o notebook, como CSV: `6.2,1.40`
- Serviço BLE: `2d514649-4c65-426f-7820-202600000001`
- Característica READ/NOTIFY: `2d514649-4c65-426f-7820-202600000002`

## Passo a passo do teste

1. Preserve uma cópia do firmware físico que funciona. Abra `bluetooth-test/bluetooth-test.ino` na Arduino IDE, usando **ESP32 by Espressif Systems core 3.x**, placa **ESP32 Dev Module**.
2. Carregue o sketch na placa, conectada por USB a uma **fonte estável**. Desconecte a alimentação antes de alterar cabos. As ligações dos dois potenciômetros permanecem as mesmas.
3. No Monitor Serial 115200, procure `LifeBox BLE anunciado` e valores como `6.2,1.40`. Se reiniciar aqui, investigue alimentação, cabo USB, placa e versão do core.
4. No **notebook com Bluetooth ligado**, abra a página de teste: `https://lifebox-expotech.onrender.com/ble-test.html` em **Chrome ou Edge**.
5. Clique **Conectar ESP32 físico**, selecione **LifeBox BLE**, e gire cada potenciômetro.
6. Os valores devem variar na página mesmo com **Wi-Fi do ESP32 desativado**. Internet pode ser necessária apenas para carregar a página do Render, não para a transmissão BLE.

**Observações:** Web Bluetooth requer HTTPS ou localhost e um navegador compatível. Não é suportado nativamente no Safari do iPhone. Se a placa tiver Arduino-ESP32 core 4.x, a API BLE mudou: use 3.x para este código de teste. Os valores simulados não são medições clínicas.

**Limite:** os dados ficam **apenas no navegador**, sem envio ao Render, MySQL ou dashboard principal. Se o BLE funcionar, a integração poderá ser planejada numa etapa posterior. Ao encerrar o teste, regrave `firmware-real/sketch.ino` na placa para restaurar OLED, LEDs, buzzer e funcionamento offline.

## Firmware completo + Bluetooth integrado ao dashboard

O firmware de teste inicial acima continua disponível em `bluetooth-test/bluetooth-test.ino`. Para o teste completo, agora com seleção remota de órgão, use **[`lifebox-ble-full/lifebox-ble-full.ino`](lifebox-ble-full/lifebox-ble-full.ino)**.

Esse novo sketch parte da **versão offline testada** e mantém:

- OLED e a tela de abertura, seis órgãos selecionáveis pelo dashboard, temperatura, impacto, faixa térmica por órgão e acento de CENÁRIO.
- Potenciômetros no GPIO34 e GPIO35, ambos aumentando no sentido usado na montagem.
- LED verde GPIO25 e vermelho GPIO26, buzzer passivo 2 kHz no GPIO27 (sem reiniciar PWM a cada loop).
- Botão BOOT no GPIO0: 2 segundos para pausar/retomar.
- Bluetooth BLE com o **mesmo serviço/característica** já testados anteriormente, notificações a cada 500 ms.

**Novo firmware BLE v2 (necessário regravar na placa):** inicia com transporte **PAUSADO**, sem alarme. O formato agora é `temperatura,impacto,ativo,indiceOrgao,versao`, exemplo `6.2,1.40,0,0,2`. O terceiro campo indica o estado **real da caixa física**, o quarto confirma o órgão no OLED e o quinto identifica o firmware v2. O dashboard alerta quando recebe telemetria de firmware antigo, que não permite iniciar/pausar pelo navegador. A característica de comando BLE (`2d514649-4c65-426f-7820-202600000003`) recebe `START` e `PAUSE` (estado do transporte), além de HEART, LUNG, KIDNEY, LIVER, PANCREAS ou INTESTINE (órgão), com propriedade WRITE. Não usa Wi-Fi. Se ocorrer reinício com rádio BLE + OLED, confira a alimentação e recorra ao sketch offline preservado caso necessário. A integração foi demonstrada na caixa física durante a ExpoTech.

### Como testar no dashboard principal

1. Na Arduino IDE, abra o novo sketch na pasta `lifebox-ble-full`, selecione **ESP32 Dev Module**, core **3.x**, e envie para a placa.
2. Com a placa alimentada, confirme que o OLED aparece e que os potenciômetros, LEDs e buzzer continuam respondendo localmente.
3. No notebook com Chrome ou Edge e Bluetooth ativo, abra `https://lifebox-expotech.onrender.com` depois do deploy.
4. Em **FONTE**, selecione **ESP32 FÍSICO**, ao lado de **SIMULADOR** e **ESP32 / WOKWI**. Essa seleção apenas revela o botão de conexão no planejamento; não abre o Bluetooth automaticamente.
5. No bloco **Planejamento Inteligente do Transporte**, escolha o órgão no seletor **ÓRGÃO** (ao lado do **CENÁRIO DE DEMONSTRAÇÃO**).
6. Clique em **Conectar ESP32 físico** (visível apenas quando a fonte ESP32 FÍSICO estiver selecionada), escolha **LifeBox BLE** na janela do navegador e conecte.
7. O OLED deve mostrar o órgão escolhido e a faixa correspondente; o dashboard confirma quando a leitura BLE confirma a alteração. A escolha continua usando o seletor de órgãos do planejamento, sem segundo seletor.
8. O ESP32 v2 começa pausado. Em **Controle do transporte**, pressione **INICIAR TRANSPORTE**. O navegador envia `START` por BLE, aguarda a confirmação do ESP32 e só então inicia a **simulação do percurso na API**. A cada atualização, o mapa usa a posição e o progresso da execução logística simulada. **PAUSAR TRANSPORTE** e **Reiniciar** controlam a caixa e a simulação do mapa. O botão BOOT (segurar 2 s) também pausa/retoma o percurso quando a execução foi iniciada pela interface.
9. Gire os potenciômetros. **Temperatura** e **impacto** vêm do ESP32; **umidade, bateria e sinal são valores visuais simulados**, rotulados SIMULADO, e não medições reais. Com transporte ATIVO, temperatura fora da faixa do órgão **OU** impacto a partir de 3,5 g aciona LED vermelho e buzzer. Quando estiver pausado, nenhum dos dois aciona, mesmo que os valores sejam críticos.
10. O mesmo botão **Desconectar ESP32 físico** encerra a conexão mas mantém a fonte ESP32 FÍSICO selecionada, permitindo reconectar. **Por segurança na demonstração, perda/desconexão BLE pausa a caixa**; o botão BOOT continua disponível para operação local. Para voltar ao Simulador ou Wokwi, troque a opção em **FONTE**. A API recebe **apenas os comandos da simulação logística** (start/stop/resume/reset), nunca as leituras BLE da caixa.

**Limite arquitetural:** no modo BLE, **temperatura e impacto, estado do botão BOOT, sinais lógicos e alertas locais** refletem a caixa. **Umidade, bateria e sinal são números sintéticos gerados pelo navegador e claramente identificados como SIMULADO**. Mapa, rota, percentual percorrido, gráficos históricos e timeline são informações da **simulação logística online**, não GPS nem telemetria da caixa física. O navegador converte `totalProgress` (0–1) da simulação em percentual (0–100) e usa `currentPosition` para movimentar o marcador. Nenhuma leitura BLE é enviada à API ou ao banco; somente os comandos de iniciar/pausar/reiniciar o trajeto. A caixa funciona normalmente mesmo sem a conexão BLE.

### Voltar à versão segura

Abra [`../firmware-real/sketch.ino`](../firmware-real/sketch.ino) e envie novamente pela Arduino IDE. Esse arquivo **não foi alterado** por esta experiência.

### Faixas térmicas usadas pela caixa experimental

Os valores abaixo reproduzem o módulo `src/config/organProfiles.js`. São faixas do **modelo acadêmico**, não parâmetros validados para transporte clínico.

| Órgão     | Código BLE | Faixa simulada |
| --------- | ---------- | -------------- |
| Coração   | HEART      | 4–8 °C         |
| Pulmão    | LUNG       | 0–4 °C         |
| Rim       | KIDNEY     | 0–4 °C         |
| Fígado    | LIVER      | 0–4 °C         |
| Pâncreas  | PANCREAS   | 0–4 °C         |
| Intestino | INTESTINE  | 0–4 °C         |

**Regra experimental dos atuadores (firmware BLE v2):** `TRANSPORTE_ATIVO AND (TEMPERATURA_CRITICA OR IMPACTO_CRITICO)`, sendo `TEMPERATURA_CRITICA = temperatura < minimoOrgao OR temperatura > maximoOrgao` e `IMPACTO_CRITICO = impacto >= 3.5 g`. Os limites de temperatura são inclusivos; 3,5 g já é impacto crítico no modelo demonstrativo. LED verde indica transporte ativo e sem alerta, LED vermelho e buzzer indicam alerta; quando o BOOT pausa o transporte, ambos ficam desligados. A caixa processa essa regra localmente, mesmo se o notebook desconectar.

| Transporte ativo | Temperatura crítica | Impacto crítico | LED vermelho / Buzzer         |
| ---------------- | ------------------- | --------------- | ----------------------------- |
| Não              | Qualquer            | Qualquer        | Desligados                    |
| Sim              | Não                 | Não             | Desligados (LED verde ligado) |
| Sim              | Sim                 | Não             | Ligados                       |
| Sim              | Não                 | Sim             | Ligados                       |
| Sim              | Sim                 | Sim             | Ligados                       |

**Atenção ao diagnóstico:** se o dashboard mostra impacto crítico mas a caixa não apita, confira o sketch efetivamente gravado. Alterar o GitHub não atualiza automaticamente a memória flash do ESP32. Firmware anterior podia iniciar ATIVO e acionar apenas por temperatura. Regrave `bluetooth-test/lifebox-ble-full/lifebox-ble-full.ino` na Arduino IDE e confirme no Serial a inicialização `LIFEBOX FISICA BLE PRONTA`. No BLE v2, a caixa inicia PAUSADA; não confunda o status logístico da aplicação online com o bit local do ESP32.

A escolha de órgão no **Planejamento Inteligente** é a fonte única da seleção. Quando BLE está ativo, a alteração é encaminhada ao OLED sem mudar o perfil da API/Wokwi, mesmo durante uma demonstração logística. Não existe um seletor de órgão BLE separado: primeiro escolha **ESP32 FÍSICO** em **FONTE**, depois use o botão **Conectar ESP32 físico** que aparecerá no planejamento.

**Validação presencial concluída no escopo acadêmico:** firmware BLE, OLED, seleção de órgãos, potenciômetros, atuadores e dashboard foram utilizados na ExpoTech 2026/2. Isso não substitui ensaio de confiabilidade de longo prazo, segurança elétrica, sensores clínicos ou certificação médica.

### Diagnóstico no Monitor Serial (115200 baud)

Depois de gravar o firmware BLE v2, a cada 2 segundos aparece uma linha como:

```text
BLEv2 ATIVO=0 TEMP=6.0 TEMP_CRIT=0 IMPACTO=4.20 IMPACTO_CRIT=1 ALARME=0
```

- `ATIVO=0`: caixa pausada; **LED vermelho e buzzer desligados**, mesmo com impacto crítico.
- `ATIVO=1` e `IMPACTO_CRIT=1`: alarme ligado mesmo com temperatura normal.
- `ATIVO=1` e `TEMP_CRIT=1`: alarme ligado mesmo com impacto normal.
- Se `ALARME=1` no Serial, mas LEDs/buzzer não ligarem, verificar GPIO25/26/27, ligações e `BUZZER PWM: OK`.
- Se não aparecer a identificação `BLEv2`, o sketch novo ainda não foi gravado/rodado corretamente.

Na fonte **ESP32 FÍSICO**, os mesmos botões **INICIAR TRANSPORTE**, **PAUSAR TRANSPORTE** e **Reiniciar** são usados nas três fontes. No modo físico, comandam **tanto o ESP32 via BLE quanto a simulação logística da API que movimenta o mapa**. Eles são habilitados apenas quando a telemetria confirma firmware v2. A seleção de órgão continua sendo feita no planejamento. O estado também pode mudar via BOOT (segurar 2 s), e o dashboard espelha essa mudança pela telemetria.

### Reotimização: só o mapa pausa

Quando uma condição logística dispara uma **recomendação de nova rota factível**:

1. O motor logístico **pausa automaticamente o deslocamento simulado** e conserva a posição e o percentual percorrido no mapa.
2. O ESP32 físico **permanece ativo** pelo BLE, sem receber `PAUSE`: temperatura, impacto, OLED, LED vermelho e buzzer continuam funcionando conforme a regra digital `ATIVO AND (TEMP_CRÍTICA OR IMPACTO_CRÍTICO)`.
3. A **isquemia consumida continua aumentando enquanto o mapa aguarda**, mesmo com o deslocamento parado. Isso também vale para pausas manuais depois do início do transporte. O relógio acadêmico usa o fator `SIMULATION_TIME_SCALE` configurado no backend; não equivale a um cronômetro clínico real.
4. Ao clicar em **APLICAR NOVO PLANO**, a API revalida a solução com a isquemia atualizada, retoma a rota a partir da posição congelada e **preserva o tempo de espera**. Se o novo plano deixou de ser viável, a API rejeita a proposta e a rota continua pausada até outra decisão.
5. O dashboard apresenta `REOTIMIZAÇÃO · MAPA PAUSADO`. O indicador do ESP32 deixa explícito quando a **caixa física segue ativa**. Não foi adicionada tela de espera ao OLED.

O tempo de isquemia para somente quando o transporte é **concluído** ou **reiniciado**. O ESP32 e o navegador não transmitem dados BLE para o backend. O mapa recebe posições geradas pelo motor de simulação logística, não GPS físico.

## Marco de conclusão e premiação

- **28/11/2026 — 1º lugar, categoria Interface, ExpoTech & Engineering 2026/2 — UniFECAF.**
- Caixa final: acabamento preto, tampa vermelha, OLED externo, dois potenciômetros identificados **TEMPERATURA** e **IMPACTO**, LEDs e buzzer no interior.
- Com Bluetooth BLE, a seleção do órgão no dashboard atualiza o OLED; temperatura, impacto, estado do transporte e alertas aparecem no navegador.
- No modo físico, **mapa e isquemia são simulações acadêmicas**, não GPS nem relógio clínico. Durante reotimização só o mapa é pausado.
- O firmware completo da apresentação fica na pasta **`bluetooth-test/lifebox-ble-full/`**. O diretório **`firmware-real/`** é a versão antiga sem Bluetooth, mantida como alternativa.
