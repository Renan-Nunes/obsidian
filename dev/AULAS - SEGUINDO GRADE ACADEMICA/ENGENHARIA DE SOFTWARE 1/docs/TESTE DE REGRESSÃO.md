```run-python
# Sistema atualizado com uma nova funcionalidade
def login(usuario, senha):
    if usuario == "admin" and senha == "123456":
        return "Acesso permitido"

    # Nova funcionalidade
    if usuario == "auditor" and senha == "654321":
        return "Acesso permitido"

    return "Acesso negado"


# Testes de regressão (funcionalidades antigas)
def test_login_admin():
    assert login("admin", "123456") == "Acesso permitido"

def test_senha_incorreta():
    assert login("admin", "999999") == "Acesso negado"

def test_campos_vazios():
    assert login("", "") == "Acesso negado"


# Teste da nova funcionalidade
def test_login_auditor():
    assert login("auditor", "654321") == "Acesso permitido"


# Execução dos testes
testes = [
    test_login_admin,
    test_senha_incorreta,
    test_campos_vazios,
    test_login_auditor
]

for teste in testes:
    try:
        teste()
        print(f"[PASSOU] {teste.__name__}")
    except AssertionError:
        print(f"[FALHOU] {teste.__name__}")
```