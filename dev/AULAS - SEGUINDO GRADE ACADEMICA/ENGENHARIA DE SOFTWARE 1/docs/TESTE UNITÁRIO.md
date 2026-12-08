
```run-python
import unittest

# Unidade do sistema
def validar_senha(senha):
    return len(senha) >= 8


# Testes unitários
class TestValidarSenha(unittest.TestCase):

    def test_senha_valida(self):
        self.assertTrue(validar_senha("123456789"))

    def test_senha_invalida(self):
        self.assertFalse(validar_senha("123"))

    def test_senha_limite(self):
        self.assertTrue(validar_senha("12345678"))

    def test_senha_vazia(self):
        self.assertFalse(validar_senha(""))


# Execução dos testes
unittest.main(argv=[""], verbosity=2, exit=False)
```