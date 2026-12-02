# Checklist de Evidências Acadêmicas

Este checklist registra o estado final da entrega acadêmica e das evidências versionadas.

## MVP e operação

- [x] Dashboard funcionando.
- [x] Cálculo do plano ótimo.
- [x] Alternativas terrestres, helicóptero e multimodais demonstradas.
- [x] Cenários de temperatura e impacto no modo DEMO.
- [x] LED e buzzer virtuais.
- [x] Atraso operacional sem acionar atuadores críticos.
- [x] Gráficos/telemetria no dashboard.
- [x] Física dinâmica.
- [x] Resumo final do transporte.
- [x] Reotimização recomendada e aplicada com confirmação do operador.

## IoT / Wokwi

- [x] ESP32 executado no Wokwi Web.
- [x] DHT22, MPU6050, GPS, bateria e RSSI integrados.
- [x] OLED, LED e buzzer integrados.
- [x] Telemetria enviada por HTTPS ao Render.
- [x] ESP32 ONLINE no dashboard.
- [x] Backend vinculando leitura à execução ativa.
- [x] Gráficos IoT preenchidos.
- [x] Análise Física usando a execução IoT.
- [x] Resumo final IoT com telemetria agregada.
- [x] Cenários manuais da caixa bloqueados no modo IOT.
- [x] Condições Logísticas disponíveis no modo IOT.
- [x] Reotimização e troca de rota funcionando durante IOT.
- [x] Capturas finais IoT adicionadas usando o padrão da pasta (**9/9**).

## Caixa física BLE — versão premiada da ExpoTech

- [x] Firmware BLE v2, pinagem e instruções em [`bluetooth-test/`](../bluetooth-test/README.md).
- [x] Integração BLE local com o navegador, seleção de órgãos e confirmação do estado ativo/pausado.
- [x] OLED, dois potenciômetros, LEDs e buzzer apresentados em montagem física na ExpoTech.
- [x] Acabamento da caixa (preto/vermelho) e etiquetas dos controles concluídos.
- [x] Regra local dos atuadores testada com temperatura e impacto críticos durante transporte ativo.
- [x] Marco do **1º lugar em Interface** documentado em [entrega-premiada.md](evidencias/entrega-premiada.md).
- [ ] Fotos finais da montagem/premiação ainda não versionadas; arquivos originais precisam ser publicados no repositório.

## Fundamentos acadêmicos

- [x] Diagrama C4 Context/Container atualizado para ESP32/Wokwi + Render + Aiven.
- [x] Evidência do padrão Strategy.
- [x] Evidência do padrão Observer.
- [x] Avaliação SOLID documentada.
- [x] Regra combinacional de geração de `EVENTO_CRITICO` documentada.
- [x] Circuito Logisim sequencial com D Flip-Flop funcional.
- [x] Tabela de estados e reset assíncrono documentados.
- [x] Quatro evidências visuais atuais do Flip-Flop adicionadas (**4/4**).

## Qualidade

- [x] Baseline **histórica** em setembro/2026: commit `1a2dbd7e85bdce0def0d02ff3b5b68257cb11fb2`, CI #152.
- [x] Nova CI validada em **02/12/2026** para o projeto com BLE e reotimização: [GitHub Actions](https://github.com/sandrozdb/lifebox-smart-organ-transport/actions/runs/46933785993).
- [x] **122 testes**: 121 aprovados; 0 falhas; 1 ignorado.
- [x] Checagens de sintaxe, ESLint, Prettier e cobertura passaram.
- [x] Playwright E2E aprovado.
- [x] Integração MySQL dedicada aprovada.
- [x] Build Docker aprovado.
- [x] Teste de vínculo IoT → execução ativa.
- [x] Teste de associação dispositivo → transporte.
- [x] Teste de Condições Logísticas no modo IOT.

## Cloud

- [x] Backend público no Render.
- [x] URL atual `https://lifebox-expotech.onrender.com`.
- [x] `GET /api/health` público respondendo.
- [x] Aiven for MySQL conectado via TLS/CA.
- [x] Persistência validada após redeploy.
- [x] Variáveis/credenciais fora do GitHub.
- [x] Auto Deploy do Render validado a partir da `main`.
- [x] CI/CD documentado em `docs/ci-cd.md`.
- [x] Checklist de deploy atualizado em `docs/deployment-checklist.md`.
- [x] Capturas finais Render/Aiven/CI/health/dashboard adicionadas (**8/8**).

## Evidências históricas

- [x] 20 capturas pré-cloud preservadas.
- [x] Evidência antiga de Cloud marcada explicitamente como histórica.
- [x] Circuito Logisim sequencial e quatro capturas eletrônicas atuais preservados.

## Estado final

**Sistema, IoT, Cloud e requisitos acadêmicos principais estão concluídos e validados.** O pacote visual final contém IoT `9/9`, Cloud `8/8` e Eletrônica/Logisim `4/4`.

A baseline de 09/09/2026 (CI #152) é **histórica**. A versão ampliada BLE foi validada com **122 testes, 121 aprovados e 1 ignorado**, além de lint, formatação, E2E, integração MySQL e Docker em 02/12/2026. Veja [CI aprovada](https://github.com/sandrozdb/lifebox-smart-organ-transport/actions/runs/46933785993) e [release v1.1.0](https://github.com/sandrozdb/lifebox-smart-organ-transport/releases/tag/v1.1.0).

Use:

- `docs/evidencias/iot/README.md` para as capturas IoT;
- `docs/evidencias/cloud/README.md` para Render/Aiven/CI;
- `docs/evidencias/eletronica/README.md` para Logisim;
- `docs/evidencias/README.md` como catálogo geral.
