# Olá, eu sou o Lucas 👋

Estudo **SRE e DevOps** e aprendo construindo: monitoramento, automações e APIs em Python, além de apps que resolvem coisas do meu dia a dia.

## Projetos em destaque

### Confiabilidade e monitoramento

- **[Healthcheck com Prometheus e Grafana](https://github.com/lucasdossantosxl-cyber/healthcheck-prometheus)**: consulta URLs em paralelo, expõe métricas e mostra falhas e recuperação em um dashboard. Sobe com Docker Compose.
- **[Monitor HTTP](https://github.com/lucasdossantosxl-cyber/SRE_Projeto01)**: mede disponibilidade e tempo de resposta, abre incidentes após falhas consecutivas e registra a recuperação. Usa só a biblioteca padrão do Python.

### Automação e APIs

- **[Automação de planilhas](https://github.com/lucasdossantosxl-cyber/Automa-ao-Planilhas)**: consolida vendas de CSV e XLSX, calcula o faturamento, gera um PDF e confere o valor final.
- **[Gerenciador de Conselhos](https://github.com/lucasdossantosxl-cyber/gerenciador-de-conselhos)**: API em FastAPI que consulta um serviço externo e guarda o histórico em SQLite.

### Apps

- **[Repique](https://github.com/lucasdossantosxl-cyber/app-gym)**: diário de treino para Android que funciona offline e sem conta, com interface baseada no openGym.
- **[Inglês de hoje](https://github.com/lucasdossantosxl-cyber/ingles-diario)**: uma tarefa de inglês por dia, alternando aula e conversa por voz com IA.

## Tecnologias

**Linguagens:** Python, JavaScript, Kotlin  
**Observabilidade:** Prometheus, Grafana  
**Infraestrutura e CI:** Docker, GitHub Actions  
**APIs e dados:** FastAPI, Flask, SQLite

## Destaque: dashboard de SLO

[![Dashboard de SLO no Grafana durante uma falha simulada](https://raw.githubusercontent.com/lucasdossantosxl-cyber/healthcheck-prometheus/main/docs/slo-falha.png)](https://github.com/lucasdossantosxl-cyber/healthcheck-prometheus)

Disponibilidade, error budget e burn rate no Grafana, com dados do Prometheus. A imagem mostra uma falha simulada: o serviço cai, o alerta dispara e o dashboard registra o impacto.

[Como funciona](https://github.com/lucasdossantosxl-cyber/healthcheck-prometheus/blob/main/docs/DASHBOARD_SLO.md)
