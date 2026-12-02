# Entrega premiada — ExpoTech & Engineering 2026/2

**Resultado:** 🏆 **1º lugar na categoria Interface**, UniFECAF — **28 de novembro de 2026**.

## O que foi apresentado

- **LifeBox — Smart Organ Transport**, sistema acadêmico de apoio à decisão logística.
- Dashboard com três fontes selecionáveis: **SIMULADOR**, **ESP32 / WOKWI** e **ESP32 FÍSICO**.
- Caixa física acabada em **preto com tampa vermelha**, adesivos da identidade LifeBox, OLED frontal e dois potenciômetros identificados **TEMPERATURA** e **IMPACTO**.
- ESP32 Dev Module conectado por **Bluetooth BLE ao navegador**, com seleção remota de órgãos, faixa exibida no OLED e telemetria física simulada nos potenciômetros.
- LEDs e buzzer ligados à regra local de criticidade, respeitando o estado do transporte.
- Planejamento e reotimização de rotas via Pesquisa Operacional: mapa e isquemia **simulados**, com a isquemia continuando durante uma pausa logística.

## Evidências disponíveis no repositório

- [Capturas do dashboard](dashboard/README.md) — telas históricas do sistema com mapa, alertas, PO e física.
- [IoT virtual / Wokwi](iot/README.md) — HTTPS e integração em nuvem.
- [Cloud](cloud/README.md) — Render, Aiven, health check.
- [Eletrônica](eletronica/README.md) — circuito de Logisim.
- [Firmware físico BLE](../../bluetooth-test/README.md) — comportamento e pinagem.
- [Roteiro da demonstração](../demo-guide.md) — execução atual.

**Limite das evidências:** as capturas digitais versionadas são de etapas anteriores. **As fotografias do protótipo final e da entrega do prêmio ainda não estão versionadas nesta pasta.** Incluí-las futuramente permitirá comprovar visualmente o acabamento e o resultado, sem depender de imagens hospedadas fora do GitHub.

## Fotos recomendadas para registrar no GitHub

1. **caixa-frente.jpg** — painel OLED, botões de temperatura/impacto e logos.
2. **caixa-traseira.jpg** — acabamento e alimentação USB.
3. **premiacao.jpg** — grupo no palco recebendo o certificado/cheque.
4. **trofeu-premiacao.jpg** — registro individual segurando a premiação.

Ao adicionar fotos, confirme a autorização das pessoas retratadas para uso público e evite dados pessoais ou números de conta/identificação que possam estar legíveis.

## Aviso

Trata-se de **protótipo acadêmico e demonstrativo**. Os controles representam temperatura e impacto simulados; o percurso não usa GPS físico e nenhum órgão real é transportado, refrigerado ou monitorado clinicamente.
