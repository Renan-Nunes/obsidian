```run-python
# Sistema de fiscalização
class SistemaFiscalizacao:

    def __init__(self):
        self.processos = {}

    def cadastrar_processo(self, descricao):
        if not descricao.strip():
            return None

        protocolo = len(self.processos) + 1
        self.processos[protocolo] = descricao

        return protocolo

    def consultar_processo(self, protocolo):
        return self.processos.get(protocolo)


# Teste de aceitação baseado nas regras do negócio
def test_aceitacao():
    sistema = SistemaFiscalizacao()

    # Critério 1: Permitir cadastro de processo
    protocolo = sistema.cadastrar_processo("Auditoria 001")
    assert protocolo is not None
    print("[ACEITO] Cadastro de processo")

    # Critério 2: Impedir cadastro sem descrição
    assert sistema.cadastrar_processo("") is None
    print("[ACEITO] Validação da descrição")

    # Critério 3: Gerar protocolo automaticamente
    assert isinstance(protocolo, int)
    assert protocolo > 0
    print("[ACEITO] Geração de protocolo")

    # Critério 4: Consultar processo pelo protocolo
    assert sistema.consultar_processo(protocolo) == "Auditoria 001"
    print("[ACEITO] Consulta de processo")


# Execução
try:
    test_aceitacao()
    print("\n[SUCESSO] Critérios de aceitação atendidos")
except AssertionError:
    print("\n[FALHOU] Critérios de aceitação não atendidos")
```