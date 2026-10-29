# Simulador de Pipeline de Processador com Arduino

Recurso didático para a disciplina de **Arquitetura de Computadores (UFMA)**. O projeto usa uma matriz de LEDs 4x4, um LED RGB e um botão num Arduino para mostrar, passo a passo, como as instruções percorrem o pipeline de um processador (busca, decodificação, execução e escrita de resultado) e o que acontece quando surgem conflitos (hazards).

## O que o simulador mostra

Cada linha da matriz de LEDs representa uma instrução e cada coluna, um estágio do pipeline. O LED RGB indica o estado da simulação. Um ciclo de clock dura 1 segundo.

| Modo | Descrição | Status |
|---|---|---|
| Sem pipeline | Instruções executadas uma de cada vez, para servir de comparação | Implementado |
| Pipeline normal | Estágios sobrepostos entre instruções | Implementado |
| Hazard estrutural | Conflito de uso de recurso | Implementado |
| Hazard de dados | Dependência entre instruções (stalls) | Implementado |
| Hazard de controle | Desvios e seus custos | Implementado |
| Predição de desvio estática | | Em desenvolvimento |
| Predição de desvio dinâmica (perceptron) | | Em desenvolvimento |

## Como usar

1. Monte o circuito conforme os pinos definidos em `Simulador/Simulador.ino` (matriz 4x4 nos pinos 0 a 13, 18 e 19; LED RGB em A1 a A3; botão em A0).
2. Grave `Simulador/Simulador.ino` no Arduino pela Arduino IDE.
3. Para trocar de modo, aperte o botão enquanto o LED verde piscar (janela de 3 segundos). Os modos avançam em sequência.
4. `Test/TesteDeHardware.ino` serve para conferir se todos os LEDs estão ligados corretamente.

## Dashboard web (opcional)

A pasta `frontend/` tem um dashboard em React que exibe o pipeline, as métricas e o log de eventos, conectando-se ao Arduino pela Web Serial API (use Chrome ou Edge).

```bash
cd frontend
npm install
npm start   # abre em http://localhost:3000
```

Observação: o dashboard está em fase inicial e usa dados de exemplo (`src/utils/mockData.js`). O sketch do Arduino ainda não envia dados pela serial.

## Estrutura

```
Simulador/   código principal do Arduino (C/C++)
Test/        teste de hardware dos LEDs
frontend/    dashboard em React
```

## Equipe e contribuições

- **Hissa Bárbara:** dashboard web em React (visualização do pipeline, métricas, log de eventos e conexão serial) e desenvolvimento da saída em JSON e das simulações de predição de desvio (histórico do projeto).
- **Marcelo Cardoso:** estrutura do projeto, máquina de estados e janela de decisão, simulações sem pipeline e pipeline normal, e os hazards estrutural, de dados e de controle.

Histórico completo em [Commits](../../commits/main).

## Próximos passos

- Implementar as predições de desvio estática e dinâmica
- Enviar o estado da simulação pela serial para alimentar o dashboard
- Adicionar foto e esquema do circuito
