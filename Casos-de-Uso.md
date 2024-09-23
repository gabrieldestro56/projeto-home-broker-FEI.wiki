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


# Especificações

<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_01 Realizar Cadastro</td>
</tr>
<tr>
    <td>Função</td>
    <td>Permitir que o usuário faça seu cadastro e acesse o sistema.</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Usuário</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>-</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>O usuário está cadastrado e tem acesso liberado ao sistema.</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O usuário acessa a tela de cadastro;<br>
        2. O sistema solicita informações para o cadastro;<br>
        3. O usuário preenche as informações de Nome completo, CPF, telefone, e-mail, senha;<br>
        4. O usuário envia o formulário preenchido;<br>
        5. O sistema valida as informações recebidas do usuário; e<br>
        6. O sistema registra o usuário com sucesso.
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        <b>A1: Informações inválidas</b><br>
        Repetir os passos 1 a 4 do fluxo principal;<br>
        5. O sistema não invalida as informações recebidas do usuário; e<br>
        6. O sistema notifica o usuário sobre as informações inválidas;<br>
        7. O sistema volta a solicitar as informações ao usuário.<br><br>
        <b>A2: CPF já cadastrado</b><br>
        Repetir os passos 1 a 4 do fluxo principal;<br>
        5. O sistema identifica que o CPF do usuário já está cadastrado;<br>
        6. O sistema notifica alertando que já existe uma conta com esse CPF;<br>
        7. O sistema redireciona o usuário a tela de login.<br>

    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        -
    </td>
</tr>
</table>
