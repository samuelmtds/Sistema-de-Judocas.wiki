<h3>E1 - Adicionar Aluno</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
<tr>
        <th>03</th>
        <th>F.P + FA02 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
    <th>03</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados foram preenchidos ?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados inputados foram válidos ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Não</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Campos obrigatórios não foram preenchidos ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Cadastro confirmado?</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Não</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Corrigi dados ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Preencheu os campos vazios ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>
</table>
<h1>Especificações</h1>
<p>Deve estar com a aplicação iniciada</p>
<p>Possuir as informações do aluno</p>

<h1>Procedimentos</h1>
<ol>1 - Clicar em "Cadastrar aluno"</ol>
<ol>2 - Inserir dados do aluno</ol>
<ol>3 - Clicar em "confirmar"</ol>

<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
           <th>CPF</th>
           <th>Telefone</th>
           <th>e-mail</th>
       </tr>
       <tr>
           <th>Leandro</th>
           <th>37648735289</th>
           <th>11988756738</th>
           <th>leandro@fpj</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Confirma o cadastro do aluno</th>
       </tr>
       <tr>
           <th>Fornece o N° do Filiado</th>
       </tr>
       <tr>
           <th>Emiti carteira de Filiado</th>
       </tr>
</table>
<br>
<br>
<br>
<h3>E2 - Buscar Aluno</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Foi fornecido os dados do aluno?</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados inputados foram válidos ?</th>
        <th>Sim</th>
        <th>Não</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Aluno foi Encontrado?</th>
        <th>Sim</th>
        <th>Não</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Apresentou mensagem solicitando "Dados Validos" ?</th>
        <th>Não</th>
        <th>Sim</th>
</tr>

</table>
<h1>Especificações</h1>
<p>Ter as informações do aluno desejado</p>
<p>Possuir o aluno cadastrado no sistema</p>

<h1>Procedimentos</h1>
<ol>1 - Seleciona "Pesquisar Aluno"</ol>
<ol>2 - Inserir dados do aluno</ol>
<ol>3 - Clicar em "Buscar"</ol>

<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
       </tr>
       <tr>
           <th>CPF</th>
       </tr>
       <tr>
           <th>Leandro</th>
       </tr>
       <tr>
           <th>37648735289</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Exibe tela de Busca de Alunos</th>
       </tr>
       <tr>
           <th>Retorna uma lista de possíveis alunos, com base nos dados inseridos</th>
       </tr>
</table>
<br>
<br>
<br>
<h3>E3 – Atualizar Aluno</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
<tr>
        <th>03</th>
        <th>F.P + FA02 + FP</th>
</tr>
<tr>
        <th>04</th>
        <th>F.P + FA03 + FP</th>
</tr>
<tr>
        <th>05</th>
        <th>F.P + FA03 + FA02 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
    <th>03</th>
    <th>04</th>
    <th>05</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Foi inserido o N° de Registro do aluno?</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Não</th>
        <th>Não</th>
        <th>Não</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Foi necessário inserir outros dados do aluno ?</th>
        <th>Não</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados obrigatórios foram preenchidos?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Sim</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Atualização foi efetuada?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Dados foram Corrigidos?</th>
        <th>.</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>

</table>
<h1>Especificações</h1>
<p>Possuir matricula ou outros dados do aluno cadastrados no sistema (</p>
<p>Estar com o sistema iniciado na tela principal</p>

<h1>Procedimentos</h1>
<ol>1 - Clicar em "Atualizar Aluno"</ol>
<ol>2 - Inserir matricula do aluno ou dados deste cadastrado no sistema</ol>
<ol>3 - Entrar com novos dados do Aluno</ol>
<ol>4 - Seleciona a opção "Atualizar Dados"</ol>


<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
           <th>CPF</th>
           <th>Telefone</th>
           <th>e-mail</th>
           <th>matricula</th>
       </tr>
       <tr>
           <th>Leandro</th>
           <th>37648735289</th>
           <th>11988756738</th>
           <th>leandro@fpj</th>
           <th>14344561</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Exibe tela de Atualização dos Alunos</th>
       </tr>
       <tr>
           <th>Mostra os dados do Aluno a ser atualizado/th>
       </tr>
       <tr>
           <th>Confirma atualização de dados do Aluno</th>
       </tr>
</table>
<br>
<br>
<br>
<h3>E4 - Adicionar Professor</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
<tr>
        <th>03</th>
        <th>F.P + FA02 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
    <th>03</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados foram preenchidos ?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados inputados foram válidos ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Não</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Campos obrigatórios não foram preenchidos ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Cadastro confirmado?</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Não</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Corrigie dados ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Preencheu os campos vazios ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>
</table>
<h1>Especificações</h1>
<p>Deve estar com a aplicação iniciada</p>
<p>Possuir as informações do aluno</p>

<h1>Procedimentos</h1>
<ol>1 - Clicar em "Cadastrar aluno"</ol>
<ol>2 - Inserir dados do aluno</ol>
<ol>3 - Clicar em "confirmar"</ol>

<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
           <th>CPF</th>
           <th>Telefone</th>
           <th>e-mail</th>
       </tr>
       <tr>
           <th>Leandro</th>
           <th>37648735289</th>
           <th>11988756738</th>
           <th>leandro@fpj</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Confirma o cadastro do aluno</th>
       </tr>
       <tr>
           <th>Fornece o N° do Filiado</th>
       </tr>
       <tr>
           <th>Emiti carteira de Filiado</th>
       </tr>
</table>
<br>
<br>
<br>
<h3>E5 - Buscar Professor</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
<tr>
        <th>03</th>
        <th>F.P + FA02 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
    <th>03</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados foram preenchidos ?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados inputados foram válidos ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Não</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Campos obrigatórios não foram preenchidos ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Cadastro confirmado?</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Não</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Corrigie dados ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Preencheu os campos vazios ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>
</table>
<h1>Especificações</h1>
<p>Deve estar com a aplicação iniciada</p>
<p>Possuir as informações do aluno</p>

<h1>Procedimentos</h1>
<ol>1 - Clicar em "Cadastrar aluno"</ol>
<ol>2 - Inserir dados do aluno</ol>
<ol>3 - Clicar em "confirmar"</ol>

<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
           <th>CPF</th>
           <th>Telefone</th>
           <th>e-mail</th>
       </tr>
       <tr>
           <th>Leandro</th>
           <th>37648735289</th>
           <th>11988756738</th>
           <th>leandro@fpj</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Confirma o cadastro do aluno</th>
       </tr>
       <tr>
           <th>Fornece o N° do Filiado</th>
       </tr>
       <tr>
           <th>Emiti carteira de Filiado</th>
       </tr>
</table>
<br>
<br>
<br>
<h3>E6 – Atualizar Professor</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
<tr>
        <th>03</th>
        <th>F.P + FA02 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
    <th>03</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados foram preenchidos ?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados inputados foram válidos ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Não</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Campos obrigatórios não foram preenchidos ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Cadastro confirmado?</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Não</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Corrigie dados ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Preencheu os campos vazios ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>
</table>
<h1>Especificações</h1>
<p>Deve estar com a aplicação iniciada</p>
<p>Possuir as informações do aluno</p>

<h1>Procedimentos</h1>
<ol>1 - Clicar em "Cadastrar aluno"</ol>
<ol>2 - Inserir dados do aluno</ol>
<ol>3 - Clicar em "confirmar"</ol>

<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
           <th>CPF</th>
           <th>Telefone</th>
           <th>e-mail</th>
       </tr>
       <tr>
           <th>Leandro</th>
           <th>37648735289</th>
           <th>11988756738</th>
           <th>leandro@fpj</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Confirma o cadastro do aluno</th>
       </tr>
       <tr>
           <th>Fornece o N° do Filiado</th>
       </tr>
       <tr>
           <th>Emiti carteira de Filiado</th>
       </tr>
</table>
<br>
<br>
<br>
<h3>E7 - Adicionar Entidade</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
<tr>
        <th>03</th>
        <th>F.P + FA02 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
    <th>03</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados foram preenchidos ?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados inputados foram válidos ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Não</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Campos obrigatórios não foram preenchidos ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Cadastro confirmado?</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Não</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Corrigie dados ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Preencheu os campos vazios ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>
</table>
<h1>Especificações</h1>
<p>Deve estar com a aplicação iniciada</p>
<p>Possuir as informações do aluno</p>

<h1>Procedimentos</h1>
<ol>1 - Clicar em "Cadastrar aluno"</ol>
<ol>2 - Inserir dados do aluno</ol>
<ol>3 - Clicar em "confirmar"</ol>

<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
           <th>CPF</th>
           <th>Telefone</th>
           <th>e-mail</th>
       </tr>
       <tr>
           <th>Leandro</th>
           <th>37648735289</th>
           <th>11988756738</th>
           <th>leandro@fpj</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Confirma o cadastro do aluno</th>
       </tr>
       <tr>
           <th>Fornece o N° do Filiado</th>
       </tr>
       <tr>
           <th>Emiti carteira de Filiado</th>
       </tr>
</table>
<br>
<br>
<br>
<h3>E8 - Buscar Entidade</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
<tr>
        <th>03</th>
        <th>F.P + FA02 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
    <th>03</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados foram preenchidos ?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados inputados foram válidos ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Não</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Campos obrigatórios não foram preenchidos ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Cadastro confirmado?</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Não</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Corrigie dados ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Preencheu os campos vazios ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>
</table>
<h1>Especificações</h1>
<p>Deve estar com a aplicação iniciada</p>
<p>Possuir as informações do aluno</p>

<h1>Procedimentos</h1>
<ol>1 - Clicar em "Cadastrar aluno"</ol>
<ol>2 - Inserir dados do aluno</ol>
<ol>3 - Clicar em "confirmar"</ol>

<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
           <th>CPF</th>
           <th>Telefone</th>
           <th>e-mail</th>
       </tr>
       <tr>
           <th>Leandro</th>
           <th>37648735289</th>
           <th>11988756738</th>
           <th>leandro@fpj</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Confirma o cadastro do aluno</th>
       </tr>
       <tr>
           <th>Fornece o N° do Filiado</th>
       </tr>
       <tr>
           <th>Emiti carteira de Filiado</th>
       </tr>
</table>
<br>
<br>
<br>
<h3>E9 – Atualizar Entidade</h3>

<h1>Tabela de cenários</h1>
<table>
<tr>
        <th><b>Nº</b></th>
        <th><b>Cenário</b></th>
</tr>
<tr>
        <th>01</th>
        <th>F.P</th>
<tr>
        <th>02</th>
        <th>F.P + FA01 + FP</th>
</tr>
<tr>
        <th>03</th>
        <th>F.P + FA02 + FP</th>
</tr>
</table>

<table>
<h1>Tabela de decisão</h1>
<tr>
    <th>.</th>
    <th>Condição</th>
    <th>01</th>
    <th>02</th>
    <th>03</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados foram preenchidos ?</th>
        <th>Sim</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Dados inputados foram válidos ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Não</th>
</tr>
<tr>
        <th>Decisão</th>
        <th>Campos obrigatórios não foram preenchidos ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>

<tr>
        <th>Ação</th>
        <th>Cadastro confirmado?</th>
        <th>Sim</th>
        <th>Não</th>
        <th>Não</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Corrigie dados ?</th>
        <th>.</th>
        <th>Sim</th>
        <th>Sim</th>
</tr>
<tr>
        <th>Ação</th>
        <th>Preencheu os campos vazios ?</th>
        <th>.</th>
        <th>.</th>
        <th>Sim</th>
</tr>
</table>
<h1>Especificações</h1>
<p>Deve estar com a aplicação iniciada</p>
<p>Possuir as informações do aluno</p>

<h1>Procedimentos</h1>
<ol>1 - Clicar em "Cadastrar aluno"</ol>
<ol>2 - Inserir dados do aluno</ol>
<ol>3 - Clicar em "confirmar"</ol>

<h1>Valores</h1>
<table>
       <tr>
           <th>Nome</th>
           <th>CPF</th>
           <th>Telefone</th>
           <th>e-mail</th>
       </tr>
       <tr>
           <th>Leandro</th>
           <th>37648735289</th>
           <th>11988756738</th>
           <th>leandro@fpj</th>
       </tr>
</table>

<h1>Resultados</h1>
<table>
       <tr>
           <th><b>Ação do Sistema<b></th>
       </tr>
       <tr>
           <th>Confirma o cadastro do aluno</th>
       </tr>
       <tr>
           <th>Fornece o N° do Filiado</th>
       </tr>
       <tr>
           <th>Emiti carteira de Filiado</th>
       </tr>
</table>