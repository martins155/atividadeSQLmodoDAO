1) 
 model/aluno.py
class Aluno:
    def __init__(self, id=None, nome="", idade=0, nota=0.0):
        self.id = id
        self.nome = nome
        self.idade = idade
        self.nota = nota

2)
# dao/aluno_dao.py
import sqlite3
from model.aluno import Aluno

class AlunoDAO:
    def __init__(self, db_name="alunos.db"):
        self.conn = sqlite3.connect(db_name)
        self.cursor = self.conn.cursor()
        self._criar_tabela()

    def _criar_tabela(self):
        self.cursor.execute("""
            CREATE TABLE IF NOT EXISTS alunos (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                nome TEXT NOT NULL,
                idade INTEGER NOT NULL,
                nota REAL NOT NULL
            )
        """)
        self.conn.commit()

  3)
    def inserir(self, aluno: Aluno):
        self.cursor.execute(
            "INSERT INTO alunos (nome, idade, nota) VALUES (?, ?, ?)",
            (aluno.nome, aluno.idade, aluno.nota)
        )
        self.conn.commit()
  4)
    def listar(self):
        self.cursor.execute("SELECT * FROM alunos")
        return self.cursor.fetchall()
  5)  
    def buscar(self, id):
        self.cursor.execute("SELECT * FROM alunos WHERE id = ?", (id,))
        return self.cursor.fetchone()

6) 
    def atualizar(self, aluno: Aluno):
        self.cursor.execute(
            "UPDATE alunos SET nome=?, idade=?, nota=? WHERE id=?",
            (aluno.nome, aluno.idade, aluno.nota, aluno.id)
        )
        self.conn.commit()


   7)
    def excluir(self, id):
        self.cursor.execute("DELETE FROM alunos WHERE id=?", (id,))
        self.conn.commit()

8)
# main.py
from dao.aluno_dao import AlunoDAO
from model.aluno import Aluno

def menu():
    dao = AlunoDAO()

    while True:
        print("\n--- MENU ---")
        print("1 - Inserir aluno")
        print("2 - Listar alunos")
        print("3 - Buscar aluno por ID")
        print("4 - Atualizar aluno")
        print("5 - Excluir aluno")
        print("0 - Sair")

        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            nome = input("Nome: ")
            idade = int(input("Idade: "))
            nota = float(input("Nota: "))
            aluno = Aluno(nome=nome, idade=idade, nota=nota)
            dao.inserir(aluno)
            print("Aluno inserido com sucesso!")

        elif opcao == "2":
            alunos = dao.listar()
            if not alunos:
                print("Nenhum aluno cadastrado.")
            else:
                for a in alunos:
                    print(f"ID: {a[0]} | Nome: {a[1]} | Idade: {a[2]} | Nota: {a[3]}")

        elif opcao == "3":
            try:
                id_busca = int(input("Digite o ID do aluno: "))
                aluno = dao.buscar(id_busca)
                print(
                    f"Encontrado: ID: {aluno[0]} | Nome: {aluno[1]} | Idade: {aluno[2]} | Nota: {aluno[3]}"
                ) if aluno else print("Aluno não encontrado.")
            except ValueError:
                print("ID inválido.")

        elif opcao == "4":
            try:
                id_atualizar = int(input("ID do aluno a atualizar: "))
                existente = dao.buscar(id_atualizar)
                if not existente:
                    print("Aluno não encontrado.")
                    continue
                nome = input("Novo nome: ")
                idade = int(input("Nova idade: "))
                nota = float(input("Nova nota: "))
                aluno = Aluno(id=id_atualizar, nome=nome, idade=idade, nota=nota)
                dao.atualizar(aluno)
                print("Aluno atualizado com sucesso!")
            except ValueError:
                print("Dados inválidos.")

        elif opcao == "5":
            try:
                id_excluir = int(input("ID do aluno a excluir: "))
                existente = dao.buscar(id_excluir)
                if not existente:
                    print("Aluno não encontrado.")
                    continue
                dao.excluir(id_excluir)
                print("Aluno excluído com sucesso!")
            except ValueError:
                print("ID inválido.")

        elif opcao == "0":
            print("Saindo...")
            break

        else:
            print("Opção inválida!")

if __name__ == "__main__":
    menu()








   



















        
