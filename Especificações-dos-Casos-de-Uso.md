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
    <td>Usuário, Sistema</td>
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
        <td>Usuário, Sistema</td>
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

## Editar Dados do Perfil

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
            <p>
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
            -
        </td>
    </tr>
</table>

## Adicionar Fundos

<table border="1">
    <tr>
        <td><b>Caso de Uso</b></td>
        <td><b>Descrição</b></td>
    </tr>
    <tr>
        <td>Identificador</td>
        <td>UC_04 - Adicionar Fundos</td>
    </tr>
    <tr>
        <td>Função</td>
        <td>Permitir que o usuário adicione fundos à sua carteira utilizando cartões de débito ou crédito.</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Usuário, Sistema</td>
    </tr>
    <tr>
        <td>Pré-Condições</td>
        <td>O usuário deve estar autenticado no sistema.</td>
    </tr>
    <tr>
        <td>Pós-Condições</td>
        <td>Os fundos são adicionados à carteira do usuário e o cartão de pagamento é salvo, se aplicável.</td>
    </tr>
    <tr>
        <td>Fluxo Principal</td>
        <td>
            1. O usuário acessa a área de "Adicionar Fundos";<br>
            2. O sistema solicita que o usuário insira o valor a ser adicionado;<br>
            3. O usuário insere o valor desejado;<br>
            4. O sistema solicita informações do cartão de pagamento (número do cartão, validade, CVV);<br>
            5. O usuário insere as informações do cartão;<br>
            6. O sistema processa a transação utilizando o cartão de pagamento;<br>
            7. O sistema confirma a adição de fundos à carteira do usuário e pergunta se deseja salvar o cartão;<br>
            8. O usuário opta por salvar o cartão para futuras transações;<br>
            9. O sistema salva o cartão de pagamento na conta do usuário.
        </td>
    </tr>
    <tr>
        <td>Fluxo Alternativo</td>
        <td>
            <b>A1: Cartão inválido</b><br>
            1. O usuário insere informações de cartão inválidas;<br>
            2. O sistema informa que os dados do cartão estão incorretos;<br>
            3. O sistema solicita que o usuário revise as informações e tente novamente.<br><br>
            <p>
            <b>A2: Excluir ou Editar Cartão</b><br>
            1. O usuário acessa a área de gerenciamento do cartão;<br>
            2. O sistema exibe o cartão salvo;<br>
            3. O usuário seleciona a opção de excluir ou editar o cartão;<br>
            4. O sistema processa a exclusão ou edição conforme solicitado e confirma a operação.
        </td>
    </tr>
    <tr>
        <td>Fluxo de Exceção</td>
        <td>
            -
        </td>
    </tr>
</table>

## Realizar Ordens

<table border="1">
    <tr>
        <td><b>Caso de Uso</b></td>
        <td><b>Descrição</b></td>
    </tr>
    <tr>
        <td>Identificador</td>
        <td>UC_05 - Realizar Ordens</td>
    </tr>
    <tr>
        <td>Função</td>
        <td>Permitir que o usuário envie, cancele e modifique ordens de compra e venda de ações.</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Usuário, Sistema</td>
    </tr>
    <tr>
        <td>Pré-Condições</td>
        <td>O usuário deve estar autenticado no sistema e possuir saldo suficiente para a operação.</td>
    </tr>
    <tr>
        <td>Pós-Condições</td>
        <td>As ordens de compra ou venda são processadas conforme solicitado.</td>
    </tr>
    <tr>
        <td>Fluxo Principal</td>
        <td>
            1. O usuário acessa a área de Visualizar ações e escolhe uma ação;<br>
            2. O sistema solicita o tipo de ordem (compra ou venda);<br>
            3. O usuário escolhe entre enviar uma ordem a mercado, por quantidade, valor ou com gatilho;<br>
            4. O usuário preenche as informações necessárias (ações, quantidade, valor, etc.);<br>
            5. O sistema emite um aviso caso o usuário esteja negociando no mercado fracionário;<br>
            6. O usuário confirma a ordem;<br>
            7. O sistema processa a ordem e confirma o envio;<br>
            8. O sistema permite que o usuário consulte o status da ordem e seu histórico.
        </td>
    </tr>
    <tr>
        <td>Fluxo Alternativo</td>
        <td>
            <b>A1: Cancelamento de Ordem</b><br>
            1. O usuário acessa a lista de ordens pendentes;<br>
            2. O usuário seleciona uma ordem para cancelamento;<br>
            3. O sistema confirma o cancelamento da ordem e atualiza a lista.<br><br>
            <p>
            <b>A2: Modificação de Ordem</b><br>
            1. O usuário acessa a lista de ordens pendentes;<br>
            2. O usuário seleciona uma ordem para modificação;<br>
            3. O sistema permite que o usuário altere as informações da ordem;<br>
            4. O usuário confirma as alterações e o sistema processa a modificação.<br><br>
            <p>
            <b>A3: Visualização de Histórico</b><br>
            1. O usuário escolhe um período para visualizar o histórico;<br>
            2. O sistema exibe todas as transações realizadas no período selecionado.
        </td>
    </tr>
    <tr>
        <td>Fluxo de Exceção</td>
        <td>
           -
        </td>
    </tr>
</table>

## Gerenciar Carteira de Ações

<table border="1">
    <tr>
        <td><b>Caso de Uso</b></td>
        <td><b>Descrição</b></td>
    </tr>
    <tr>
        <td>Identificador</td>
        <td>UC_06 - Gerenciar Carteira de Ações</td>
    </tr>
    <tr>
        <td>Função</td>
        <td>Permitir que o usuário visualize e gerencie sua carteira de ações.</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Usuário, Sistema</td>
    </tr>
    <tr>
        <td>Pré-Condições</td>
        <td>O usuário deve estar autenticado no sistema.</td>
    </tr>
    <tr>
        <td>Pós-Condições</td>
        <td>A carteira de ações é atualizada conforme as ações do usuário.</td>
    </tr>
    <tr>
        <td>Fluxo Principal</td>
        <td>
            1. O usuário acessa a área de "Carteira de Ações";<br>
            2. O sistema exibe a carteira atual do usuário, incluindo as ações e suas quantidades;<br>
            3. O usuário visualiza a cotação atual das ações na carteira;<br>
            4. O usuário utiliza o botão de "negócio rápido" para realizar uma operação em uma ação selecionada;<br>
        </td>
    </tr>
    <tr>
        <td>Fluxo Alternativo</td>
        <td>
            <b>A1: Agrupamento de Ações</b><br>
            1. O usuário seleciona uma ação para agrupar;<br>
            2. O sistema solicita que o usuário nomeie o grupo;<br>
            3. O sistema cria o grupo e exibe na carteira.<br><br>
            <p>
            <b>A2: Visualização de Histórico</b><br>
            1. O usuário escolhe um período para visualizar o histórico;<br>
            2. O sistema exibe todas as transações realizadas no período selecionado.
        </td>
    </tr>
    <tr>
        <td>Fluxo de Exceção</td>
        <td>
            -
        </td>
    </tr>
</table>

## Visualizar Ações

<table border="1">
    <tr>
        <td><b>Caso de Uso</b></td>
        <td><b>Descrição</b></td>
    </tr>
    <tr>
        <td>Identificador</td>
        <td>UC_07 - Visualização das Ações</td>
    </tr>
    <tr>
        <td>Função</td>
        <td>Permitir que o usuário visualize informações das ações e configure alertas e personalizações.</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Usuário, Sistema</td>
    </tr>
    <tr>
        <td>Pré-Condições</td>
        <td>O usuário deve estar autenticado no sistema.</td>
    </tr>
    <tr>
        <td>Pós-Condições</td>
        <td>O usuário tem acesso às informações das ações, alertas configurados e visualização personalizada.</td>
    </tr>
    <tr>
        <td>Fluxo Principal</td>
        <td>
            1. O usuário acessa a área de "Visualização de Ações";<br>
            2. O sistema exibe as informações das ações em uma grade, incluindo valor atual, abertura, fechamento anterior, máximo e mínimo;<br>
            3. O sistema exibe gráficos intraday e históricos das ações selecionadas;<br>
            4. O usuário personaliza a visualização das cotações, escolhendo filtros e métricas preferidas;<br>
            5. O sistema permite que o usuário configure alertas de cotação via e-mail ou SMS;<br>
            6. O sistema sugere compras e vendas personalizadas com base no perfil do usuário;<br>
            7. O sistema exibe as maiores altas e baixas do mercado e inclui um botão de "negócio rápido" para essas ações;<br>
            
        </td>
    </tr>
    <tr>
        <td>Fluxo Alternativo</td>
        <td>
            <b>A1: Configuração de Alertas</b><br>
            1. O usuário acessa a área de configuração de alertas;<br>
            2. O usuário define os critérios para alertas de alta/baixa de cotação e escolhe o meio de notificação (e-mail ou SMS);<br>
            3. O sistema salva e ativa os alertas.<br><br>
            <p>
            <b>A2: Sugestões Personalizadas</b><br>
            1. O usuário acessa as sugestões de compra/venda personalizadas;<br>
            2. O sistema apresenta ações que podem ser interessantes para o perfil do usuário, com base em seu histórico de negociações e comportamento 
            de mercado.
        </td>
    </tr>
    <tr>
        <td>Fluxo de Exceção</td>
        <td>
            -
        </td>
    </tr>
</table>

## Simular Ações

<table border="1">
    <tr>
        <td><b>Caso de Uso</b></td>
        <td><b>Descrição</b></td>
    </tr>
    <tr>
        <td>Identificador</td>
        <td>UC_08 - Simular Ordens</td>
    </tr>
    <tr>
        <td>Função</td>
        <td>Permitir que o usuário simule ordens de compra e venda de ações sem comprometer seu saldo real.</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Usuário, Sistema</td>
    </tr>
    <tr>
        <td>Pré-Condições</td>
        <td>O usuário deve estar autenticado no sistema.</td>
    </tr>
    <tr>
        <td>Pós-Condições</td>
        <td>O sistema exibe os resultados simulados das ordens de compra ou venda.</td>
    </tr>
    <tr>
        <td>Fluxo Principal</td>
        <td>
            1. O usuário acessa a área de "Simulação de Ordens";<br>
            2. O sistema exibe uma lista de ações disponíveis para negociação;<br>
            3. O usuário seleciona a ação e define os parâmetros da simulação (quantidade de ações ou valor financeiro e tipo de ordem);<br>
            4. O sistema processa a simulação de acordo com as condições de mercado atuais;<br>
            5. O sistema exibe a ação na carteira com uma flag para diferenciá-la de ações reais;<br>
        </td>
    </tr>
    <tr>
        <td>Fluxo Alternativo</td>
        <td>
            -
        </td>
    </tr>
    <tr>
        <td>Fluxo de Exceção</td>
        <td>
           -
        </td>
    </tr>
</table>

## Exibir Guia do Iniciante

<table border="1">
    <tr>
        <td><b>Caso de Uso</b></td>
        <td><b>Descrição</b></td>
    </tr>
    <tr>
        <td>Identificador</td>
        <td>UC_09 - Guia do Usuário</td>
    </tr>
    <tr>
        <td>Função</td>
        <td>Permitir que o usuário faça o download do guia do usuário a partir de um botão na interface.</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Usuário, Sistema</td>
    </tr>
    <tr>
        <td>Pré-Condições</td>
        <td>O usuário deve estar autenticado e a funcionalidade de download deve estar habilitada no sistema.</td>
    </tr>
    <tr>
        <td>Pós-Condições</td>
        <td>O usuário faz o download do guia do usuário para seu dispositivo.</td>
    </tr>
    <tr>
        <td>Fluxo Principal</td>
        <td>
            1. O usuário acessa a interface de suporte ou ajuda do sistema;<br>
            2. O sistema exibe um botão para o download do "Guia do Usuário";<br>
            3. O usuário clica no botão de "Download do Guia do Usuário";<br>
            4. O sistema processa o pedido de download;<br>
            5. O sistema inicia o download do arquivo PDF com o guia do usuário para o dispositivo do usuário.
            6. O usuário acessa o guia em PDF.
        </td>
    </tr>
    <tr>
        <td>Fluxo Alternativo</td>
        <td>
            -
        </td>
    </tr>
    <tr>
        <td>Fluxo de Exceção</td>
        <td>
            -
        </td>
    </tr>
</table>
