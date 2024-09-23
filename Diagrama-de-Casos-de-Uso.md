# **Diagrama**

<img src="https://github.com/user-attachments/assets/823d37ef-f3d2-4155-887b-37739b02533c" width="700">


# **Tabela de Associação**

<table>
<tr>
<td><b>Caso de Uso</b></td><td><b>ID</b></td><td><b>Requisitos</b></td>
</tr>
<tr>
<td>Realizar Cadastro</td><td>UC_01</td><td>RF01, RF04</td>
</tr>

<tr>
<td>Realizar Login</td><td>UC_02</td><td>RF02, RF03, RF05, RF08, RF09</td>
</tr>

<tr>
<td>Editar Dados do Perfil</td><td>UC_03</td><td>RF06, RF07</td>
</tr>

<tr>
<td>Adicionar Fundos</td><td>UC_03</td><td>RF10, RF11, RF12</td>
</tr>

<tr>
<td>Realizar Ordens</td><td>UC_04</td><td>RF13 - RF22, RF24 - RF33</td>
</tr>

<tr>
<td>Gerenciar Carteira de Ações</td><td>UC_05</td><td>RF34 - RF40</td>
</tr>

<tr>
<td>Visualizar Ações</td><td>UC_06</td><td>RF41 - RF46, RF48, RF49</td>
</tr>

<tr>
<td>Simular Ordens</td><td>UC_07</td><td>RF23</td>
</tr>

<tr>
<td>Exibir Guia do Iniciante</td><td>UC_08</td><td>RF47</td>
</tr>

<table>

## Editar Perfil

<table border="1">
    <tr>
        <td><b>Caso de Uso</b></td>
        <td><b>Descrição</b></td>
    </tr>
    <tr>
        <td>Identificador</td>
        <td>UC_03 - Editar Dados do Perfil</td>
    </tr>
    <tr>
        <td>Função</td>
        <td>Permitir que o usuário modifique suas informações cadastrais e a senha no sistema.</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Usuário, Sistema</td>
    </tr>
    <tr>
        <td>Pré-Condição</td>
        <td>O usuário deve estar autenticado no sistema.</td>
    </tr>
    <tr>
        <td>Pós-Condição</td>
        <td>As informações do perfil, incluindo a senha, são atualizadas no sistema.</td>
    </tr>
    <tr>
        <td>Fluxo Principal</td>
        <td>
            1. O usuário acessa a área de perfil no sistema;<br>
            2. O sistema exibe as informações cadastrais atuais do usuário;<br>
            3. O usuário seleciona a opção para editar suas informações;<br>
            4. O usuário modifica os dados desejados, como nome, telefone ou e-mail;<br>
            5. Para salvar as alterações, o sistema solicita que o usuário insira a senha atual;<br>
            6. O usuário insere a senha e confirma as alterações clicando no botão "Salvar";<br>
            7. O sistema valida as alterações feitas e a senha informada;<br>
            8. O sistema atualiza as informações no perfil do usuário e exibe uma confirmação de sucesso.
        </td>
    </tr>
    <tr>
        <td>Fluxo Alternativo</td>
        <td>
            <b>A1: Dados inválidos</b><br>
            1. O usuário insere informações em um formato inválido (ex: e-mail incorreto);<br>
            2. O sistema informa que os dados fornecidos estão incorretos;<br>
            3. O sistema solicita que o usuário corrija as informações e tente novamente.<br><br>
            
            <b>A2: Alteração de Senha</b><br>
            1. O usuário seleciona a opção de alterar a senha;<br>
            2. O sistema solicita que o usuário insira o e-mail cadastrado para receber um link de alteração de senha;<br>
            3. O usuário insere o e-mail e clica em "Enviar";<br>
            4. O sistema envia um link de redefinição de senha para o e-mail informado;<br>
            5. O usuário acessa o e-mail e clica no link de redefinição de senha;<br>
            6. O sistema solicita que o usuário insira uma nova senha e a confirme;<br>
            7. O usuário insere e confirma a nova senha;<br>
            8. O sistema atualiza a senha e confirma o sucesso da operação.
        </td>
    </tr>
    <tr>
        <td>Fluxo de Exceção</td>
        <td>
            1. O sistema não consegue salvar as alterações devido a um erro técnico;<br>
            2. O sistema exibe uma mensagem de erro e solicita que o usuário tente novamente mais tarde.
        </td>
    </tr>
</table>



