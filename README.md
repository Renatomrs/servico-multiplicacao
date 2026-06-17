# Microserviço de Multiplicação — Calculadora Distribuída (A3)

Microserviço **independente** que resolve **apenas a operação de multiplicação**.
Faz parte do sistema distribuído da Calculadora A3: roda no seu próprio container
Docker, em sua própria máquina, e se comunica com o servidor central por **HTTP**.

- **Porta:** `4003`
- **Endpoints:**
  - `GET /api/operar?a=NUMERO&b=NUMERO` → executa a multiplicação
  - `GET /api/health` → verificação de saúde

## Como rodar (Docker CLI)

```bash
git clone https://github.com/Renatomrs/servico-multiplicacao.git
cd servico-multiplicacao
docker build -t multiplicacao .
docker run -d --name multiplicacao -p 4003:4003 multiplicacao

docker ps              # confirmar que está rodando
hostname -I            # descobrir o IP desta máquina (informe ao servidor central)
```

## Testar

```bash
curl "http://localhost:4003/api/operar?a=6&b=7"
# {"servico":"multiplicacao","operacao":"×","a":6,"b":7,"resultado":42}
```

## Parar / religar (tolerância a falhas)

```bash
docker stop multiplicacao     # o servidor central passa a marcar este serviço como offline
docker start multiplicacao    # volta ao ar
```

> Sistema completo: https://github.com/Renatomrs/calculadora-distribuida
