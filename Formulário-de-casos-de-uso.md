<h3>HISTÓRICO DE REVISÕES</h3>
<table>
<tr>
        <th><b>Data</b></th>
        <th><b>Versão</b></th>
        <th><b>Autor</b></th>
        <th><b>Revisão</b></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
</table>
<h3><b>REVISÕES DE DOCUMENTO</b></h3>
<table>
<tr>
        <th><b>Data</b></th>
        <th><b>Versão</b></th>
        <th><b>Nome do Revisor</b></th>
        <th><b>Informações para Contato</b></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
</table>
<h3><b>REVISÕES DE DOCUMENTO</b></h3>
<table>
<tr>
        <th><b>Data</b></th>
        <th><b>Versão</b></th>
        <th><b>Nome</b></th>
        <th><b>Informações para Contato</b></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
<tr>
        <th></th>
        <th></th>
        <th></th>
        <th></th>
</tr>
</table>
<h3>Aprovação do Documento</h3>
<table>
<tr>
        <th>Caso de Uso</th>
        <th><b>E1 - Adicionar Aluno</b></th>
</tr>
<tr>
        <th>Descrição</th>
        <th>Registra dados do aluno no sistema</th>
<tr>
        <th>Ator(es)</th>
        <th>Primário: Secretário<br>Secundário:Aluno, Professor</th>
</tr>
<tr>
        <th>Prioridade</th>
        <th>Alta</th>
</tr>
<tr>
        <th>Risco</th>
        <th>Baixo</th>
</tr>
<tr>
        <th>Pré-condições / Suposições</th>
        <th>1. O secretário está com o sistema iniciado na tela principal<br>
            2. A taxa de filiação já foi paga;</th>
</tr>
<tr>
        <th>Trigger</th>
        <th>O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação;</th>
</tr>
<tr>
        <th>Fluxo de Eventos</th>
        <th>1. O Aluno ou Professor solicita filiação de um aluno;<br>
2. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;<br>
3. O Sistema exibe a tela de cadastro de alunos;<br>
4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;<br>
5. O Secretário insere os dados do Aluno no sistema;<br>
6. O Secretário seleciona a opção “Confirmar Cadastro”;<br>
7. O Sistema confirma a filiação do Aluno e fornece o número de filiado;</th>
</tr>
<tr>
        <th>Fluxo Alternativo</th>
        <th><u>6.a Dados inválidos foram fornecidos</u><br>
6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>
6.a.2 Retorna para o passo 3.<br>
6.b <u>Dados obrigatórios não foram fornecidos</u><br>
6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>
6.b.2 Retorna para o passo 3.
</th>
</tr>
<tr>
        <th>Pós-condições</th>
        <th>1. O Sistema emitir carteira de filiado</th>
</tr>
<tr>
        <th>Requisitos não funcionais relacionados</th>
        <th><b>E1-1. Usabilidade<br>
           E1-2. Confiabilidade</b></th>
</tr>
</table>
<br>
<br>
<table>
<tr>
        <th>Caso de Uso</th>
        <th><b>E2 - Buscar Aluno</b></th>
</tr>
<tr>
        <th>Descrição</th>
        <th>Pesquisa por alunos cadastrados no sistema</th>
<tr>
        <th>Ator(es)</th>
        <th>Primário: Secretário</th>
</tr>
<tr>
        <th>Prioridade</th>
        <th>Alta</th>
</tr>
<tr>
        <th>Risco</th>
        <th>Baixo</th>
</tr>
<tr>
        <th>Pré-condições / Suposições</th>
        <th>1. O secretário está com o sistema iniciado na tela principal<br>
            2. A taxa de filiação já foi paga;</th>
</tr>
<tr>
        <th>Trigger</th>
        <th>O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação;</th>
</tr>
<tr>
        <th>Fluxo de Eventos</th>
        <th>1. O Aluno ou Professor solicita filiação de um aluno;<br>
2. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;<br>
3. O Sistema exibe a tela de cadastro de alunos;<br>
4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;<br>
5. O Secretário insere os dados do Aluno no sistema;<br>
6. O Secretário seleciona a opção “Confirmar Cadastro”;<br>
7. O Sistema confirma a filiação do Aluno e fornece o número de filiado;</th>
</tr>
<tr>
        <th>Fluxo Alternativo</th>
        <th><u>6.a Dados inválidos foram fornecidos</u><br>
6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>
6.a.2 Retorna para o passo 3.<br>
6.b <u>Dados obrigatórios não foram fornecidos</u><br>
6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>
6.b.2 Retorna para o passo 3.
</th>
</tr>
<tr>
        <th>Pós-condições</th>
        <th>1. O Sistema emitir carteira de filiado</th>
</tr>
<tr>
        <th>Requisitos não funcionais relacionados</th>
        <th><b>E1-1. Usabilidade<br>
           E1-2. Confiabilidade</b></th>
</tr>
</table>