# Projeto-Mobile-2026

## Historia de usuário

**Funcionalidades:** Agendamento de espaços desportivos

- **Como** um morador ou administrador do condomínio cidade jardim.
- **Eu quero** poder agendar um campo desportivo e ver se ele esta disponível.
- **Para** utilizar o campo para um evento.

Cenário 1 - Cadastrar uma conta no sistema

- **Dado** que eu seja um administrador do condomínio.
- **E** esteja oficialmente declarado como um administrador do condomínio.
- **E** precisse criar uma conta para um morador.
- **Quando** eu coloque as informações da nova conta.
- **Então** confirme a criação da nova conta do morador ou administardor.

Cenário 2 - Logar no sistema

- **Dado** que eu tenha uma conta já criada por um administrador.
- **E** queira entrar no sistema.
- **Quando** coloque as informações do cadastro da minha conta no sistema.
- **Então** possibilite entrar no sistema.

Cenário 3 -  Agendar espaço

- **Dado** eu queira agendar um horário para um campo.
- **E** não tenha nenhuma divida com o condomínio.
- **E** tenha conta cadastrada no condomínio.
- **E** haja um campo disponível.
- **E** haja horários disponíveis.
- **Quando** solicite a reserva de um espaço.
- **Então** mande uma notificação ou mensagem de confirmação do agendamento do espaço.

Cenário 4 - Consulte o agendamento de um espaço

- **Dado** que eu tenha agendado um espaço.
- **E** esteja logado no sistema.
- **Quando** selecionar um espaço e um horário.
- **Então** salve o espaço agendado no sistema.

Cenário 5 - Cancelar um agendamento

- **Dado** que eu queira cancelar.
- **E** esteja logado no sistema.
- **E** tenha ja tenha agendado um espaço.
- **Quando** eu clicar no botão de cancelar.
- **Então** cancele o meu agendamento no espaço.
