# Dia 12 Processos Serviços Logs
# Dia 12 - Processos, Serviços e Logs no Linux

## Objetivo

Aprender a identificar processos, monitorar recursos do sistema, verificar serviços e analisar logs com foco em SOC.

## Comandos praticados

| Comando | Função |
|---|---|
| `ps aux` | Lista os processos em execução. |
| `top` | Mostra o uso de CPU e memória em tempo real. |
| `systemctl status ssh` | Verifica o estado do serviço SSH. |
| `sudo journalctl -u ssh -n 15` | Mostra os últimos 15 registros do serviço SSH. |
| `ps aux \| head -n 15` | Limita a saída às primeiras 15 linhas. |

## O que aprendi

- Identificar processos pelo PID.
- Verificar o usuário responsável por um processo.
- Monitorar o consumo de CPU e memória.
- Identificar se um serviço está ativo.
- Analisar registros de autenticação SSH.
- Entender a diferença entre o estado atual de um serviço e seu histórico de eventos.

## Análise com foco em SOC

Durante a análise do SSH, aprendi que várias tentativas de autenticação malsucedidas seguidas de um acesso bem-sucedido podem indicar uma tentativa de força bruta, mas precisam ser investigadas antes de confirmar um ataque.

## Conclusão

Aprendi a utilizar comandos básicos do Linux para monitorar processos, verificar serviços e investigar eventos suspeitos no sistema.
