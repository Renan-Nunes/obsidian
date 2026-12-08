
```run-python
import time

# Funcionalidade do sistema
def login(usuario, senha):
    time.sleep(0.5)  # Simula o processamento

    if usuario == "admin" and senha == "123456":
        return "Acesso permitido"
    return "Acesso negado"


# Teste não funcional de desempenho
def test_desempenho_login():
    inicio = time.perf_counter()

    login("admin", "123456")

    fim = time.perf_counter()
    duracao = fim - inicio

    print(f"Tempo de resposta: {duracao:.4f} segundos")
    print("Tempo limite: 2 segundos")

    assert duracao < 2, "Tempo de resposta excedido"


# Execução do teste
try:
    test_desempenho_login()
    print("[PASSOU] Teste de desempenho")
except AssertionError as erro:
    print(f"[FALHOU] {erro}")
```