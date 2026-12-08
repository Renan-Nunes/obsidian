```run-python
# Funcionalidade do sistema
def login(usuario, senha):
    if usuario == "admin" and senha == "123456":
        return "Acesso permitido"
    return "Acesso negado"


# Testes funcionais
def test_login_valido():
    assert login("admin", "123456") == "Acesso permitido"

def test_senha_incorreta():
    assert login("admin", "999999") == "Acesso negado"

def test_usuario_inexistente():
    assert login("joao", "123456") == "Acesso negado"

def test_campos_vazios():
    assert login("", "") == "Acesso negado"


# Execução dos testes
testes = [
    test_login_valido,
    test_senha_incorreta,
    test_usuario_inexistente,
    test_campos_vazios
]

for teste in testes:
    try:
        teste()
        print(f"[PASSOU] {teste.__name__}")
    except AssertionError:
        print(f"[FALHOU] {teste.__name__}")
```

