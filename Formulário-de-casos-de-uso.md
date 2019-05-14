<h3>HISTÓRICO DE REVISÕES</h3>
<table>
<tr>
        <th><b>Data</b></th>
        <th><b>Versão</b></th>
        <th><b>Autor</b></th>
        <th><b>Revisão</b></th>
</tr>
<tr>
        <th>05/12/2009</th>
        <th>1.0</th>
        <th>Aécio Santos e Wandreson Araújo</th>
        <th></th>
<tr>
        <th>14/05/2019</th>
        <th>2.0</th>
        <th>Guilherme Belache e Samuel Monteiro</th>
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
<br>
<br>
<br>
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
        <th>1. Já existem alunos cadastrados no sistema;<br>
2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele;<br>
3. O secretário está com o sistema iniciado na tela principal.
</th>
</tr>
<tr>
        <th>Trigger</th>
        <th>O Secretário necessita dos dados de um aluno; Atualização de aluno;</th>
</tr>
<tr>
        <th>Fluxo de Eventos</th>
        <th>1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema;<br>
2. O Sistema exibe a tela de busca de alunos;<br>
3. O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>
4. O Secretário seleciona a opção “Buscar”;<br>
5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.</th>
</tr>
<tr>
        <th>Fluxo Alternativo</th>
        <th><u>4.a O Sistema não encontrou nenhum Aluno com os dados informados </u><br>
4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos;<br>
4.a.2 Retorna para o passo 2
</th>
</tr>
<tr>
        <th>Pós-condições</th>
        <th></th>
</tr>
<tr>
        <th>Requisitos não funcionais relacionados</th>
        <th><b>E1-1. Performance</th>
</tr>
</table>
<br>
<br>
<br>
<table>
<tr>
        <th>Caso de Uso</th>
        <th><b>E3 – Atualizar Aluno</b></th>
</tr>
<tr>
        <th>Descrição</th>
        <th>Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.</th>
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
        <th>1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema;<br>
2. O secretário está com o sistema iniciado na tela principal.</th>
</tr>
<tr>
        <th>Trigger</th>
        <th>Mudanças nos dados pessoais do Aluno são notificados ao Secretário por Professor ou Aluno.</th>
</tr>
<tr>
        <th>Fluxo de Eventos</th>
        <th>1. O Secretário seleciona a opção “Atualizar Aluno” no sistema;<br>
2. O Sistema exibe a tela de atualização de alunos;<br>
3. O Secretário fornece ao sistema o número de registro do Aluno a ser atualizado;<br>
4. O Sistema exibe os dados do Aluno a ser atualizado;<br>
5. O Secretário fornece os novos dados do Aluno;<br>
6. O Secretário seleciona a opção “Atualizar Dados”<br>
7. O Sistema confirma a atualização dos dados do Aluno;.</th>
</tr>
<tr>
        <th>Fluxo Alternativo</th>
        <th><u>4.a O Sistema não encontrou nenhum Aluno com os dados informados </u><br>
4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos;<br>
4.a.2 Retorna para o passo 2
</th>
</tr>
<tr>
        <th>Pós-condições</th>
        <th></th>
</tr>
<tr>
        <th>Requisitos não funcionais relacionados</th>
        <th><b>E1-1. Performance</th>
</tr>
</table>