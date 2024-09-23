# Especificações

## Realizar Cadastro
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
        5. O sistema valida as informações recebidas do usuário;<br>
        6. O sistema registra o usuário com sucesso.
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        <b>A1: Informações inválidas</b><br>
        5. O sistema não invalida as informações recebidas do usuário;<br>
        6. O sistema notifica o usuário sobre as informações inválidas;<br>
        7. O sistema volta a solicitar as informações ao usuário.<br><br>
        <p>
        <b>A2: CPF já cadastrado</b><br>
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

## Realizar Login
<table border="1">
    <tr>
        <td><b>Caso de Uso</b></td>
        <td><b>Descrição</b></td>
    </tr>
    <tr>
        <td>Identificador</td>
        <td>UC_02 - Realizar Login</td>
    </tr>
    <tr>
        <td>Função</td>
        <td>Permitir que o usuário faça login no sistema.</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Usuário</td>
    </tr>
    <tr>
        <td>Pré-Condição</td>
        <td>O usuário deve possuir um cadastro ativo no sistema.</td>
    </tr>
    <tr>
        <td>Pós-Condição</td>
        <td>O usuário está autenticado e tem acesso ao sistema.</td>
    </tr>
    <tr>
        <td>Fluxo Principal</td>
        <td>
            1. O usuário acessa a tela de login;<br>
            2. O sistema solicita o e-mail ou CPF e a senha do usuário;<br>
            3. O usuário insere suas credenciais;<br>
            4. O usuário clica no botão de "Login";<br>
            5. O sistema valida as credenciais;<br>
            6. O sistema permite o acesso do usuário ao sistema;<br>
        </td>
    </tr>
    <tr>
        <td>Fluxo Alternativo</td>
        <td>
            <b>A1: Credenciais inválidas</b><br>
            1. O usuário insere um e-mail/CPF ou senha incorretos;<br>
            2. O sistema informa que as credenciais estão incorretas;<br>
            3. O usuário é solicitado a tentar novamente.<br><br>
            <p>
            <b>A2: Bloqueio de Acesso</b><br>
            1. O usuário tenta fazer login e falha 5 vezes;<br>
            2. O sistema bloqueia o acesso do usuário;<br>
            3. O sistema envia um alerta por SMS ou e-mail informando sobre o bloqueio.<br><br>
            <p>
            <b>A3: Recuperação de Senha</b><br>
            1. O usuário clica em "Esqueci minha senha";<br>
            2. O sistema solicita o e-mail cadastrado;<br>
            3. O usuário insere o e-mail;<br>
            4. O sistema envia um email contendo um link de recuperação.
        </td>
    </tr>
    <tr>
        <td>Fluxo de Exceção</td>
        <td>
            -
        </td>
    </tr>
</table>