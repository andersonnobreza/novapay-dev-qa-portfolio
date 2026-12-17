# NovaPay — Correção de Bug e Testes de Regressão na AWS conduzidos com Agentes de IA

**Papel:** Software Engineer (Dev & QA) · **Contexto:** projeto prático baseado em um cenário real de fintech, plataforma de
pagamentos implantada na minha própria conta AWS · **Stack:** Python · AWS Lambda · API Gateway · DynamoDB · pytest ·
Claude Code · Git/GitHub

![Arquitetura da solução](architecture.png)

## O problema
Um lojista reportou uma diferença numa compra de $10.59: o recibo dizia **$10.59**, o dashboard registrou **$10.58**.
Numa plataforma de pagamentos, um centavo a menos é um defeito de precisão financeira. A regra do time para dinheiro:
todo valor é um número inteiro de centavos, nunca um float.

## O que eu fiz (dirigindo um time de agentes de IA)
- Montei um time de agentes de função no Claude Code (`qa-engineer` e `backend-developer`, definidos como arquivos em
  `.claude/agents/`) e um `CLAUDE.md` que diz a regra do dinheiro.
- Reproduzi o defeito com o carrinho exato: $4.85 + $3.55 + $2.19.
- Pedi ao agente `qa-engineer` que provasse o defeito com um teste de regressão que falhou (vermelho) antes de qualquer
  correção.
- Pedi ao agente `backend-developer` a análise de causa raiz e a correção da conta do dinheiro, numa branch só dele
  (`fix/one-cent-rounding`).
- Revisei cada plano antes de dizer go, revisei o pull request eu mesmo e fiz o merge.
- A minha parte, com as minhas palavras: [como você passou as instruções, o que você conferiu nos planos e no código].

## Resultados
- **Causa raiz encontrada:** o Python soma 4.85 + 3.55 + 2.19 como `10.589999999999998`, e o `int(price * 100)` cortou
  para 1058 centavos.
- **Correção:** dinheiro contado em centavos inteiros desde o início (`Decimal` com `ROUND_HALF_UP` explícito), no
  `app/api/novapay_api.py`.
- **Teste de regressão:** `1 failed` (`assert 1058 == 1059`) antes da correção, **8 passed** depois.
- **Validado de ponta a ponta no deploy no ar:** deploy com `novapay deploy`, mesma compra de novo: **$10.59** no
  recibo e no dashboard.
- **Entregue com revisão:** um pull request com a descrição em palavras simples, revisado e com merge feito.

## O teste
~~~python
"""NovaPay's first tests. They run without AWS: the app uses an in-memory database (MemoryStore).

Run them from the repo folder:  python3 -m pytest app/tests
Rule of the house: every amount of money is a whole number of cents (1059 = $10.59).
"""
import pytest

import novapay_api
from novapay_api import ApiError, NovaPay
from store import MemoryStore

TEST_CARD = "4242 4242 4242 4242"


def buy(*item_ids, card=TEST_CARD):
    """Buys one of each item id with a fresh in-memory NovaPay. Returns (app, payment, receipt)."""
    app = NovaPay(store=MemoryStore())
    payment, receipt = app.create_payment({"items": [{"id": i, "qty": 1} for i in item_ids],
                                           "card_number": card})
    return app, payment, receipt


def test_health():
    status, body = novapay_api.handle("GET", "/api/health", "", {}, {})
    assert status == 200
    assert body["ok"] is True
    assert body["service"] == "novapay-api"


def test_declined_card():
    with pytest.raises(ApiError) as err:
        buy("espresso", card="4000 0000 0000 0002")
    assert err.value.status == 402
    assert err.value.code == "card_declined"


def test_receipt_created():
    app, payment, receipt = buy("espresso")
    assert receipt["payment_id"] == payment["id"]
    assert app.get_receipt(receipt["id"])["payment_id"] == payment["id"]
    assert receipt["id"] in app.store.receipts


def test_fee_is_whole_cents():
    _, payment, _ = buy("oat-latte")
    for field in ("amount_cents", "fee_cents", "net_cents"):
        assert isinstance(payment[field], int), field
    assert payment["net_cents"] == payment["amount_cents"] - payment["fee_cents"]


def test_espresso_is_300_cents():
    _, payment, _ = buy("espresso")
    assert payment["amount_cents"] == 300


def test_latte_muffin_cookie_is_1059_cents():
    """Bean & Bloom cart: Oat Milk Latte 485 + Blueberry Muffin 355 + Chocolate Chip Cookie 219 = 1059."""
    _, payment, _ = buy("oat-latte", "blueberry-muffin", "choc-cookie")
    assert payment["amount_cents"] == 1059, (
        f"Latte + muffin + cookie should be 1059 cents, got {payment['amount_cents']}")


def test_oat_latte_is_485_cents():
    """A single Oat Milk Latte costs 485 cents (the old int(4.85 * 100) gave 484)."""
    _, payment, _ = buy("oat-latte")
    assert payment["amount_cents"] == 485, (
        f"Oat Milk Latte alone should be 485 cents, got {payment['amount_cents']}")


def test_latte_muffin_espresso_is_1140_cents():
    """Oat Milk Latte 485 + Blueberry Muffin 355 + Espresso 300 = 1140."""
    _, payment, _ = buy("oat-latte", "blueberry-muffin", "espresso")
    assert payment["amount_cents"] == 1140, (
        f"Latte + muffin + espresso should be 1140 cents, got {payment['amount_cents']}")
~~~

## Evidências
| O que mostra | Print |
|---|---|
| O plano do agente e o meu "go" | ![plano](01-plano-e-go.png) |
| Os agentes e o CLAUDE.md com a regra do dinheiro | ![agentes](02-agentes-e-claude-md.png) |
| O defeito: recibo $10.59, dashboard $10.58 | ![bug](03-recibo-vs-dashboard.jpg) |
| O teste de regressão, vermelho e depois verde | ![teste](04-teste-vermelho-e-verde.png) |
| O dashboard no ar com $10.59 depois do deploy | ![no ar](05-dashboard-no-ar.png) |
| O pull request com merge e o histórico | ![pr](06-pr-e-historico.jpg) |

## Como funciona
1. Reproduzir o defeito com o carrinho exato numa cópia do app.
2. Provar o defeito com um teste que falha.
3. Corrigir a conta do dinheiro, rodar os testes até passarem, e fazer o deploy.
4. Comprar o mesmo carrinho de novo no app no ar, depois revisar e fazer o merge do pull request.

## O que eu aprendi
- Dar contexto e restrições explícitas antes de mandar executar muda o resultado.
- Revisar o plano antes do "go" é onde se evita retrabalho — foi onde garantiu que a correção "atacaria" a causa raiz
- A regra prática é contar dinheiro em centavos inteiros desde a origem

---
Anderson Nobre · https://www.linkedin.com/in/anderson-n-b31473110/

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
