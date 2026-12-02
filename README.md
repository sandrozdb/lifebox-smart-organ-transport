<p align="center">
  <img src="assets/cover.svg" alt="LifeBox — Smart Organ Transport" width="100%">
</p>

# LifeBox — Smart Organ Transport 🏆

[![CI](https://github.com/sandrozdb/lifebox-smart-organ-transport/actions/workflows/ci.yml/badge.svg)](https://github.com/sandrozdb/lifebox-smart-organ-transport/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js 20+](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)](package.json)
![Status](https://img.shields.io/badge/Projeto-ExpoTech%20campe%C3%A3o-B7192B)

**🥇 1º lugar — categoria Interface, ExpoTech & Engineering 2026/2, UniFECAF (28/11/2026).**

Sistema **acadêmico e demonstrativo** de apoio à decisão no transporte de órgãos. Combina **Pesquisa Operacional**, monitoramento, reotimização de rotas, regras digitais de alerta, um dashboard web e uma **caixa física com ESP32 conectada por Bluetooth Low Energy (BLE)**. O projeto foi desenvolvido e apresentado em equipe; este repositório reúne a implementação e as evidências técnicas.

> **Aviso:** protótipo de ensino/validação tecnológica, **não é equipamento médico certificado** e não realiza transporte, conservação ou medição clínica real de órgãos. Leituras físicas de temperatura e impacto são simuladas com potenciômetros e as faixas térmicas são didáticas.

## Acesse o projeto

| Recurso               | Link                                                                                                             |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Dashboard público     | [LifeBox no Render](https://lifebox-expotech.onrender.com)                                                       |
| Repositório e código  | [GitHub](https://github.com/sandrozdb/lifebox-smart-organ-transport)                                             |
| Simulação ESP32/Wokwi | [Circuito virtual](https://wokwi.com/projects/473749722940837889)                                                |
| Vídeo pitch           | [Apresentação no YouTube](https://youtu.be/vHY02qPTlms)                                                          |
| Laboratório IoT       | [Demonstrações IoT](https://lifebox-expotech.onrender.com/iot-lab.html)                                          |
| Verificação da API    | [Health check](https://lifebox-expotech.onrender.com/api/health)                                                 |
| Relatório técnico     | [Relatório ExpoTech 2026.2](https://drive.google.com/file/d/1QynkaTLEhogxJ3Zx2oLrSgxc0kLJ3rbX/view?usp=drivesdk) |

**Versão final publicada:** [LifeBox v1.1.0 — ExpoTech 2026/2](https://github.com/sandrozdb/lifebox-smart-organ-transport/releases/tag/v1.1.0) · [CI verde](https://github.com/sandrozdb/lifebox-smart-organ-transport/actions/workflows/ci.yml).

## Projeto premiado na ExpoTech 2026/2

O LifeBox conquistou o **primeiro lugar na categoria Interface** da ExpoTech & Engineering 2026/2 da UniFECAF, em **28 de novembro de 2026**. A demonstração contou com a aplicação web e a montagem física em uma caixa preta com tampa vermelha, **OLED, dois potenciômetros, ESP32, LEDs e buzzer**.

As fotos da premiação e da montagem final foram registradas durante a apresentação. As capturas versionadas no repositório documentam principalmente a execução digital e a integração virtual; a documentação das evidências físicas e do reconhecimento está em [docs/evidencias/README.md](docs/evidencias/README.md).

### Dashboard e arquitetura em funcionamento

![Dashboard do projeto](docs/evidencias/dashboard/01-dashboard-normal.png)

_Captura do dashboard acadêmico; consulte as demais evidências para o planejamento, alertas, mapa e reotimização._

## Três fontes de demonstração

O seletor **FONTE** do dashboard apresenta três opções com os mesmos controles **Iniciar transporte / Pausar transporte / Reiniciar**:

| Fonte             | Dados de temperatura / impacto                                            | Integração                                                                        |
| ----------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **SIMULADOR**     | Gerados pelo backend (DEMO)                                               | Atualiza dashboard, gráficos, alertas, mapa e execução simulada                   |
| **ESP32 / WOKWI** | Sensores **virtuais** (DHT22/MPU6050 etc.)                                | ESP32 Wokwi → HTTPS → Render/Express → Aiven MySQL                                |
| **ESP32 FÍSICO**  | **Potenciômetros** de uma caixa física conectada por **BLE** ao navegador | ESP32 real ↔ navegador/dashboard; sem Wi-Fi ou envio das leituras BLE ao servidor |

**Importante no modo físico:**

- **Temperatura, impacto, órgão selecionado, estado ativo/pausado e criticidade** são sincronizados com a caixa pelo Bluetooth. A faixa térmica selecionada no dashboard aparece no OLED.
- O navegador requer **Chrome/Edge em ambiente compatível com Web Bluetooth**, com Bluetooth habilitado e página HTTPS. A conexão só começa após clicar em **Conectar ESP32 físico**.
- **Umidade, bateria e sinal** são explicitamente exibidos como **SIMULADO**, não são sensores da caixa física.
- **Percurso, posição no mapa, isquemia e planejamento** vêm do **motor de simulação logística no servidor**, não de GPS real na caixa. Os comandos Iniciar/Pausar/Reiniciar sincronizam o transporte físico BLE com a simulação do percurso.
- **Nenhuma leitura da caixa física é persistida no Render/Aiven.** Gráficos históricos e timeline do sistema online não representam medições físicas.
- O firmware físico BLE funcional está em [bluetooth-test/lifebox-ble-full/](bluetooth-test/lifebox-ble-full/lifebox-ble-full.ino). O firmware **offline anterior**, preservado como fallback, está em [firmware-real/](firmware-real/README.md).

### Lógica digital dos atuadores

```text
ALARME = TRANSPORTE_ATIVO AND (TEMPERATURA_CRITICA OR IMPACTO_CRITICO)
```

O **LED verde** indica funcionamento sem alerta, e **LED vermelho + buzzer** sinalizam condição crítica durante o transporte ativo. No protótipo acadêmico, impacto crítico é **≥ 3,5 g simulado**, e temperatura crítica significa sair da **faixa do órgão selecionado**. Os limites da faixa são inclusivos; o alarme fica desligado quando o transporte é pausado. Os valores demonstrativos são controlados localmente pelos potenciômetros.

Os **seis perfis acadêmicos** selecionáveis são coração, pulmão, rim, fígado, pâncreas e intestino, conforme [perfis e limites do modelo](bluetooth-test/README.md#faixas-térmicas-usadas-pela-caixa-experimental).

### Planejamento e reotimização

O motor de **Pesquisa Operacional** calcula percursos terrestres, aéreos e multimodais com base em restrições e no tempo de isquemia. Quando ocorre uma condição logística que exige reotimização, **o mapa congela na posição corrente e aguarda um novo plano**, mas a **isquemia continua aumentando no relógio acadêmico**. No modo BLE, **a caixa continua ativa** e monitorando o estado físico. O operador aplica o novo plano para retomar o deslocamento.

O tempo é **acelerado para fins didáticos**; não deve ser interpretado como um relógio clínico real.

## Tecnologias

- **Backend:** Node.js 20+, Express, APIs REST, arquitetura de serviços e testes automatizados.
- **Frontend:** HTML, CSS, JavaScript, gráficos e mapas com Leaflet/OpenStreetMap.
- **Cloud e persistência:** Render, Docker, Aiven MySQL e TLS; segredos fora do repositório.
- **IoT virtual:** ESP32/Wokwi com DHT22, MPU6050, GPS virtual, OLED, LEDs e buzzer; telemetria HTTPS.
- **IoT físico:** ESP32 Dev Module, dois potenciômetros B10K, OLED SSD1306, LEDs, buzzer passivo e **Web Bluetooth (BLE)**.
- **Otimização:** Pesquisa Operacional, planejamento multimodal e reotimização.
- **Qualidade:** `node:test`, ESLint, Prettier, c8, Playwright, MySQL de integração e GitHub Actions.
- **Eletrônica:** lógica combinacional e estudo sequencial complementar com D Flip-Flop no Logisim.

## Como executar localmente

Requisitos: **Node.js 20+** e, para persistência, **MySQL 8** ou o repositório em memória configurado no ambiente.

```bash
npm ci
cp .env.example .env
npm run setup-db
npm start
```

No Windows/PowerShell, substitua `cp` por `Copy-Item .env.example .env`.

Acesse `http://localhost:3000`. As variáveis de ambiente e as credenciais são documentadas em [docs/cloud-secrets.md](docs/cloud-secrets.md), sem segredos no código.

### Testes e validação

```bash
npm run check
npm run lint
npm run format:check
npm test
npm run coverage
npm run e2e
```

O CI da branch `main` executa essas verificações e também integração MySQL e build Docker. **Os resultados do badge acima são sempre os da execução mais recente; não confunda os números de uma baseline histórica com o estado atual.** Veja [Testing and QA](docs/testing-and-qa.md) e [GitHub Actions](https://github.com/sandrozdb/lifebox-smart-organ-transport/actions).

## Documentação

**Última validação do código:** [CI verde em 02/12/2026](https://github.com/sandrozdb/lifebox-smart-organ-transport/actions/runs/46933609881) — 121 testes aprovados, 1 skip condicional, 5 E2E, integração MySQL e build Docker. Consulte também as [notas da entrega premiada](docs/RELEASE_NOTES_EXPO_2026_2.md).

| Tema                      | Referência                                             |
| ------------------------- | ------------------------------------------------------ |
| **Demonstração premiada** | [Guia atualizado](docs/demo-guide.md)                  |
| **Firmware BLE da caixa** | [Manual BLE](bluetooth-test/README.md)                 |
| **Hardware e conexões**   | [Hardware](docs/hardware.md)                           |
| **Arquitetura**           | [C4, design patterns e decisões](docs/architecture.md) |
| **IoT/Wokwi**             | [Fluxo virtual e BLE](docs/iot.md)                     |
| **Pesquisa Operacional**  | [Otimização](docs/operations-research.md)              |
| **Física**                | [Modelo didático](docs/physics.md)                     |
| **Cloud/Deploy**          | [Infraestrutura](docs/cloud.md)                        |
| **Banco de dados**        | [Persistência](docs/database.md)                       |
| **QA**                    | [Testes e CI](docs/testing-and-qa.md)                  |
| **Evidências visuais**    | [Pacote de evidências](docs/evidencias/README.md)      |
| **Relatório dos marcos**  | [Histórico e entregas](docs/ci-cd.md)                  |

## Organização dos arquivos

```text
public/             dashboard, CSS, gráficos, Web Bluetooth
src/                API Express, serviços, planejador, banco
bluetooth-test/     firmware BLE v2 e testes experimentais históricos
firmware-real/      firmware físico offline preservado (fallback)
firmware/           ESP32 virtual Wokwi / integração HTTPS
simulator/          gerador de dados DEMO
electronics/        circuitos acadêmicos Logisim
database/           schema MySQL
docs/               documentação, relatórios e evidências
tests/              testes unitários, integração e E2E
.github/workflows/  pipeline CI
```

## Escopo e próximos passos

A solução foi **concluída e premiada como protótipo acadêmico**. Não é validada para transporte clínico real. Melhorias futuras incluem sensores físicos calibrados, testes de segurança e privacidade, funcionamento embarcado adequado, GPS real, hardware isolado e testes regulatórios. O modo físico atual usa **controles simulados**, e o mapa permanece **simulação logística online**.

**Licença:** MIT — [LICENSE](LICENSE).
