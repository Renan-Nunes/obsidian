
```run-python
import sqlite3

# Componente 1: Banco de dados
conexao = sqlite3.connect(":memory:")

conexao.execute("""
    CREATE TABLE usuarios (
        nome TEXT,
        senha TEXT
    )
""")

conexao.execute(
    "INSERT INTO usuarios VALUES (?, ?)",
    ("admin", "123456")
)

conexao.commit()


# Componente 2: Módulo de autenticação
def login(usuario, senha):
    resultado = conexao.execute(
        "SELECT * FROM usuarios WHERE nome = ? AND senha = ?",
        (usuario, senha)
    ).fetchone()

    return resultado is not None


# Testes de integração
def test_login_valido():
    assert login("admin", "123456") == True

def test_login_invalido():
    assert login("admin", "999999") == False

def test_novo_usuario():
    conexao.execute(
        "INSERT INTO usuarios VALUES (?, ?)",
        ("auditor", "654321")
    )
    conexao.commit()

    assert login("auditor", "654321") == True


# Execução dos testes
testes = [
    test_login_valido,
    test_login_invalido,
    test_novo_usuario
]

for teste in testes:
    try:
        teste()
        print(f"[PASSOU] {teste.__name__}")
    except Exception as erro:
        print(f"[FALHOU] {teste.__name__}: {erro}")

conexao.close()
```