<?php
require 'conecta.php';


include("topo.php");
include("functions/functions.php");

if(!empty($_GET['sucesso'])) {
	$sucesso = $_GET['sucesso'];
} else {
    $sucesso = "";
}

if(!empty($_GET['Editado'])) {
	$MensagemOk = $_GET['Editado'];
} else {
    $MensagemOk = "";
}

?>

<script language="Javascript">
    function confirmacao(id,excluidoPor) {
        var resposta = confirm("Deseja remover esse procedimento?");
        if (resposta == true) {  
            window.location.href = "excluirProcedimento.php?id="+id+"&excluido="+excluidoPor; 
			}
    } 
	
    function alteraStatus(id,tipo,perfil,idFuncionario,nomeFuncionario,login,departamento,funcao) {
        var x = tipo;
		
		
        if (x == 'Revisado')
        {
             var resposta = confirm("O Procedimento foi revisado?","Procedimento");
			
        }
		else if (x == 'Elaborado')
        {
            var resposta = confirm("O Procedimento foi elaborado?");
        }
		
        else if (x == 'Autorizado')
        {
            var resposta = confirm("O Procedimento foi autorizado?");
        }
        else if (x == 'Publicado')
        {
            var resposta = confirm("O Procedimento foi publicado?");
        }
		
        if (resposta == true) {  
            window.location.href = "confirmaBotao.php?id="+id+"&tipo="+tipo+"&perfil="+perfil+"&idFuncionario="+idFuncionario+"&nomeFuncionario="+nomeFuncionario+"&login="+login+"&departamento="+departamento+"&funcao="+funcao; 
			}
		else if(resposta==false && x=='Autorizado') { 
			window.location.href = "cancelaAcao.php?id="+id+"&tipo="+tipo+"&perfil="+perfil+"&idFuncionario="+idFuncionario+"&nomeFuncionario="+nomeFuncionario+"&login="+login+"&departamento="+departamento+"&funcao="+funcao;
		}
    } 
</script>



<script type="text/javascript" src="js/jquery-1.6.1.min.js"></script>
<script type="text/javascript" src="js/jquery.alerts.js"></script>
<script type="text/javascript" src="js/vtip.js"></script>
<script type="text/javascript" language="javascript" src="js/jquery.dataTables.js"></script>
<style type="text/css" title="currentStyle">
    @import "styles/demo_page.css";
    @import "styles/demo_table.css";
    .dataTables_length select{width:70px;}
    .dataTables_paginate {
        margin-bottom: 40px;
    }
</style>
<script type="text/javascript" charset="utf-8">
    $(document).ready(function() {
        $("#example").dataTable();
    } );
</script>


<div id="meioPrincipal">
    <div id="posicionaConteudo" style="widht:300px;">
	
        <div id="conteudoTabela">
            <div id="introTabela">
                <table style="width: 1260px; font-size: 14px !important;" class="display" id="example">
                    <thead>
                        <tr>
                            <th style="height: 16px; background-color: #CCC;padding-top:5px;text-align:center;"><span 
							style="color: white; font-weight:bold; font-family:Tahoma, Geneva, sans-serif; ">Concluido</span>
							</th>
                            
                            <th style="height: 16px; background-color: #CCC;padding-top:5px;text-align:center;"><span style="color: white; font-weight:bold; font-family:Tahoma, Geneva, sans-serif; ">
							Nome
                                </span>
                            </th>
							<th style="height: 16px; background-color: #CCC;padding-top:5px;text-align:center;"><span style="color: white; font-weight:bold; font-family:Tahoma, Geneva, sans-serif; ">
							Descrição
                                </span>
                            </th>
                            <th style="height: 16px; background-color: #CCC;padding-top:5px;text-align:center;"><span style="color: white; font-weight:bold; font-family:Tahoma, Geneva, sans-serif; ">
							Data Inicio
                                </span>
                            </th>
							<th style="height: 16px; background-color: #CCC;padding-top:5px;text-align:center;"><span style="color: white; font-weight:bold; font-family:Tahoma, Geneva, sans-serif; ">
							Data Fim
                                </span>
                            </th>
							<th style="height: 16px; background-color: #CCC;padding-top:5px;text-align:center;widht: 90px;"><span style="color: white; font-weight:bold; font-family:Tahoma, Geneva, sans-serif; ">
							Status
                                </span>
                            </th>
							<th style="height: 16px; background-color: #CCC;padding-top:5px;text-align:center;widht: 90px;"><span style="color: white; font-weight:bold; font-family:Tahoma, Geneva, sans-serif; ">
							Situação
                                </span>
                            </th>
                            <th style="height: 16px; background-color: #CCC;padding-top:5px;text-align:center;"><span style="color: white; font-weight:bold; font-family:Tahoma, Geneva, sans-serif; ">
							Ações
                                </span>
                            </th>
                        </tr>
                    </thead>


                    <tbody>
<?php
$query = "SELECT CA.COD_ATIVIDADE AS COD_ATIVIDADE,
	   CA.DESCRICAO AS DESCRICAO,
	   CA.DATA_INICIO AS DATA_INICIO,
	   CA.DATA_FIM AS DATA_FIM,
	   CASE CA.STATUS
	   WHEN '1' THEN 'Pendente'
	   WHEN '2' THEN 'Em Desenvolvimento'
	   WHEN '3' THEN 'Em Teste'
	   WHEN '4' THEN 'Concluido'
	   END AS STATUS,
	   CASE CA.SITUACAO
	   WHEN '1' THEN 'ATIVO'
	   ELSE 'INATIVO'
	   END AS SITUACAO,
	   F.NOME_FUNC AS NOME_FUNCIONARIO
FROM DuoSystem.Cadatro_atividades CA,
	 DuoSystem.Funcionario AS F
WHERE CA.CODIGO_FUNC = F.CODIGO_FUNC
ORDER BY COD_ATIVIDADE";

$sql = mysql_query($query);

while ($array = mysql_fetch_array($sql)) {  

$status = $array['STATUS'];
$datahoje = date('Ymd');
$proxData = subDayIntoDate($datahoje,1);
$proxData2 = subDayIntoDate($datahoje,2);

$date = $array['data_validade'];
$backdate = subDayIntoDate($date,3);

 ?>			
	   
                            <tr>

							
							
                              <td align="center" style="width:110px; min-height: 23px; border-bottom: 1px solid #dadada; background-color: #f5f5f5"> 
							  
							  
							  <?php if($status == 4) { ?>
                                        <a href="#" title="Status Concluido" style="cursor: default;"><img src="images/confirm.png" /></a>
                                    <?php } ?>                 
                                </td>

                                <td align="center" style="width:900px; min-height: 23px; border-bottom: 1px solid #dadada; background-color: #f5f5f5"><?php echo $array["NOME_FUNCIONARIO"]; ?></td>
                                <td align="center" style="width:900px; min-height: 23px; border-bottom: 1px solid #dadada; background-color: #f5f5f5"><?php echo $array["DESCRICAO"]; ?></td>
								<td align="center" style="width:900px; min-height: 23px; border-bottom: 1px solid #dadada; background-color: #f5f5f5"><?php echo $array["DATA_INICIO"]; ?></td>
								<td align="center" style="width:496px; min-height: 23px; border-bottom: 1px solid #dadada; background-color: #f5f5f5"><?php echo $array["DATA_FIM"]; ?></td>
								<td align="center" style="width:50px; min-height: 23px; border-bottom: 1px solid #dadada; background-color: #f5f5f5"><?php echo $array["STATUS"]; ?></td>
                                <td align="center" style="width:250px; min-height: 23px; border-bottom: 1px solid #dadada; background-color: #f5f5f5"><?php echo $array["SITUACAO"]; ?></td>
								
								
								<td align="center" style="width:250px; min-height: 23px; border-bottom: 1px solid #dadada; background-color: #f5f5f5"> 
									<a href="editarProcedimento.php?id=<?php echo $array["id_proc"]; ?>" title="Editar Atividade"><img src="images/editar.gif"  /></a>
								</td>
                            </tr>

                        <?php } ?>
                    </tbody>
                </table>


            </div>



        </div>
    </div>
</div>
</div>
</div>





<?php if ($sucesso == 1) { ?>
    <script type="text/javascript" > 
        alert("Procedimento incluido com sucesso!");
    </script> 
<meta HTTP-EQUIV='refresh' CONTENT='1;URL=index.php'/>
<?php } ?>



<?php if ($MensagemOk == 'ok') {
    ?>
    <script type="text/javascript">
        alert('Editado com Sucesso!');

    </script> 
	
<meta HTTP-EQUIV='refresh' CONTENT='1;URL=index.php'/>
<?php } ?>


<?php include("rodape.php"); ?>