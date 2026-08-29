# Sistema-Banc-rio-Simples-Java-POO-
Projeto simples de um sistema bancário feito em Java, criado para praticar os conceitos básicos de Programação Orientada a Objetos (POO):

Classes e Objetos
Atributos
Construtores
Encapsulamento (atributos privados)
Getters e Setters
Métodos
if/else
Scanner (entrada de dados no terminal)

-Estrutura do projeto
SistemaBancario/
├── ContaBancaria.java   -> Classe que representa a conta bancária
├── Main.java            -> Classe principal com o menu do sistema
└── README.md


Você precisa ter o Java (JDK) instalado no computador.

Baixe os arquivos do projeto (ou clone o repositório).
Abra o terminal na pasta do projeto.
Compile os arquivos:

javac *.java
Execute o programa:

java Main
Use o menu que aparece no terminal para interagir com o sistema.

Dica: se estiver no Windows/PowerShell e os acentos aparecerem estranhos no terminal, rode com:

bash
java -Dfile.encoding=UTF-8 Main

-Funcionalidades
Criar conta: cria uma conta com nome do titular e número da conta (saldo inicia em R$ 0,00).
Consultar saldo: mostra o saldo atual da conta.
Depositar: adiciona um valor ao saldo (não aceita valores negativos ou zero).
Sacar: retira um valor do saldo (verifica se há saldo suficiente).
Mostrar informações da conta: exibe titular, número da conta e saldo.
Sair: encerra o programa.

-O que este projeto pratica

Este projeto foi feito propositalmente simples, sem banco de dados, sem frameworks e sem herança, para focar no essencial da POO:

Uma única classe (ContaBancaria) guarda os dados e o comportamento de uma conta.
Os atributos são private, e só podem ser acessados por fora através de getters (e, quando faz sentido, setters).
O saldo não tem um setSaldo() público de propósito — ele só muda através dos métodos depositar() e sacar(). Isso é encapsulamento na prática.
A classe Main cuida apenas da interação com o usuário (menu, Scanner), enquanto toda a lógica da conta fica dentro de ContaBancaria.

-Observações
O projeto trabalha com apenas uma conta por vez (para manter simples).
Se quiser evoluir o projeto, algumas ideias de próximo passo são:
Permitir múltiplas contas (usando uma lista de ContaBancaria).
Salvar os dados em um arquivo de texto.
Adicionar histórico de transações.
