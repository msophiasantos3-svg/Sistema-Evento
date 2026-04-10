# Gerenciador de Eventos
# EventManager

Sistema de cadastro e gerenciamento de eventos desenvolvido em Java, executado via terminal. A aplicação permite criar eventos, listar, participar e gerenciar inscrições de forma simples e organizada.

## Funcionalidades

- Cadastro de novos eventos  
- Listagem de eventos ordenados por data  
- Inscrição em eventos  
- Visualização dos eventos inscritos  
- Cancelamento de inscrição  
- Persistência de dados em arquivo (`events.data`)  

## Tecnologias utilizadas

- Java  
- Programação Orientada a Objetos (POO)  
- Manipulação de arquivos (FileReader e FileWriter)  
- Coleções (ArrayList)  
- API de Data e Hora (LocalDateTime)  

## Estrutura do projeto

- `Main.java`  
  Responsável pela execução do sistema, menu interativo e controle das funcionalidades.

- `Evento.java`  
  Classe que representa um evento, contendo nome, endereço, categoria, data e descrição.

- `Usuario.java`  
  Classe que representa o usuário, armazenando nome, e-mail e telefone.

## Como executar

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/eventmanager.git
Acesse a pasta do projeto:
cd eventmanager
Compile os arquivos:
javac Main/src/*.java
Execute o programa:
java -cp Main/src Main
Observações
Os eventos são armazenados automaticamente no arquivo events.data.
Caso o arquivo não exista, ele será criado durante a execução.
Autor

Desenvolvido por Sophia Santos
