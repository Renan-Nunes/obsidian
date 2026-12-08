```run-python
import sqlite3

# Banco de dados
conexao = sqlite3.connect(":memory:")

conexao.execute("""
    CREATE TABLE processos (
        id INTEGER PRIMARY KEY,
        descricao TEXT
    )
""")


# Sistema completo
class SistemaFiscalizacao:

    def __init__(self):
        self.autenticado = False

    def login(self, usuario, senha):
        self.autenticado = (
            usuario == "admin" and senha == "123456"
        )
        return self.autenticado

    def cadastrar_processo(self, descricao):
        if not self.autenticado:
            return False

        conexao.execute(
            "INSERT INTO processos (descricao) VALUES (?)",
            (descricao,)
        )
        conexao.commit()
        return True

    def consultar_processos(self):
        if not self.autenticado:
            return []

        return conexao.execute(
            "SELECT descricao FROM processos"
        ).fetchall()

    def logout(self):
        self.autenticado = False


# Teste de sistema
def test_sistema_completo():
    sistema = SistemaFiscalizacao()

    # 1. Realizar login
    assert sistema.login("admin", "123456")
    print("[PASSOU] Login")

    # 2. Cadastrar processo
    assert sistema.cadastrar_processo("Auditoria 001")
    print("[PASSOU] Cadastro de processo")

    # 3. Consultar processo cadastrado
    assert ("Auditoria 001",) in sistema.consultar_processos()
    print("[PASSOU] Consulta de processo")

    # 4. Realizar logout
    sistema.logout()
    print("[EXECUTADO] Logout")

    # 5. Verificar bloqueio após logout
    assert not sistema.cadastrar_processo("Auditoria 002")
    assert sistema.consultar_processos() == []
    print("[PASSOU] Bloqueio de acesso")


# Execução
try:
    test_sistema_completo()
    print("\n[SUCESSO] Teste de sistema aprovado")
except AssertionError:
    print("\n[FALHOU] Teste de sistema reprovado")
finally:
    conexao.close()
```