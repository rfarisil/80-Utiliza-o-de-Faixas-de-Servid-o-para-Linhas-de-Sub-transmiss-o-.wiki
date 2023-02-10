
![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)


##  1.2 Escolher Serviço 

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":80*

## 1.3 Dados do Solicitante 

*Será adicionado ao json os dados do solicitante e o endereço de correspondência*

##  1.4 Dados da interferência 

*Será adicionado ao json os dados da interferência*

##  1.5 SOLICITAC

*Será mostrado uma tela de confirmação dos dados para o usuários, após a confirmação será realizado um post no endpoint ("/api/criarProjeto/validarprojeto")*

![image](https://user-images.githubusercontent.com/124386955/218180294-bab3739a-3c17-41f5-8eef-60e05c7fca4a.png)

*ao retornar status 200 será realizado um post no endpoint ("/api/criarprojeto")*

![image](https://user-images.githubusercontent.com/124386955/218180369-9e49e01e-5357-44c4-b2d7-3af08d95ac2f.png)


### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
    "cd_Cliente": 2,
    "Vl_Potencia_Gerador": 850,
    "Vl_Trafo": 850,
    "cd_Classificacao": 80,
    "cd_Classe": 1,
    "id_Subclasse": 1,
    "dt_Art": "2022-07-06T18:39:35.497Z",
    "dt_Ligacao_Prevista": "2022-10-06T18:39:35.497Z",
    "cd_Empresa": 18,
    "in_Optante": "B",
    "ds_Titulo": "Teste criar projeto 80",
    "fg_Motor": 0,
    "fg_Disjuntor": 0,
    "fg_Optante": 1,
    "cd_Profissional_Responsavel": 359,
    "in_Viabilidade": 1,
    "in_Projeto": 0,
    "nr_Art": "785634527588736",
    "fg_Ligacao": false,
    "fg_Conexao": true,
    "cd_Uc_Vizinho": 0,
    "nr_Medidor_Vizinho": "987654",
    "cd_Categoria_Existente": 1,
    "cd_Categoria_Cadastrada": 1,
    "cd_Categoria_Escolhida": 1,
    "Vl_Carga_Total_Projetada": "850",
    "id_Finalidade_Uso": 1,
    "Ds_Titulo": "Teste criar projeto 80",
    "email_Profissional_Responsavel": "teste@teste.com",
    "enderecoInstalacao": {
      "nr_Cep": "14080470",
      "nm_Logradouro": "R VICENTE GOLFETO",
      "nm_Bairro": "JD NOVA ALIANCA",
      "nr_Imovel": "363",
      "ds_Localizacao": "U",
      "cd_Aer": "CAM001",
      "cd_Segmento": 5,
      "cd_Logradouro": 824038,
      "cd_Bairro": 69711,
      "cd_Municipio": 3543402,
      "ds_Latitude": "-10.10",
      "ds_Longitude": "-10.10"
    },

    "enderecoCliente": {
      "nr_Cep": "14080470",
      "nm_Logradouro": "R VICENTE GOLFETO",
      "nm_Bairro": "JD NOVA ALIANCA",
      "nr_Imovel": "363",
      "ds_Localizacao": "U",
      "cd_Aer": "CAM001",
      "cd_Segmento": 5,
      "cd_Logradouro": 824038,
      "cd_Bairro": 69711,
      "cd_Municipio": 3543402,
      "ds_Latitude": "-10.10",
      "ds_Longitude": "-10.10"
    },

  "enderecoCorrespondencia": {
    "nr_Cep": "14080470",
    "nm_Logradouro": "R VICENTE GOLFETO",
    "nm_Bairro": "JD NOVA ALIANCA",
    "nr_Imovel": "363",
    "ds_Localizacao": "U",
    "cd_Aer": "CAM001",
    "cd_Segmento": 5,
    "cd_Logradouro": 824038,
    "cd_Bairro": 69711,
    "cd_Municipio": 3543402,
    "ds_Latitude": "-10.10",
    "ds_Longitude": "-10.10",
    "dt_Termino": "2022-07-06T18:39:35.497Z",
    "dt_Inicio": "2022-07-06T18:39:35.497Z"
  },

    "projetoInformacoesAdicionais": {
        "latitude": "-11.11",
        "longitude": "-11.11",
        "cd_Fonte_Geradora": "2",
        "potencia_Gerador": "5",
        "carga_Atual": "5",
        "cd_Sistema_Compensacao": "01",
        "nr_Medidor_Vizinho": "987655",
        "fg_Necessita_Analise_Previa": false,
        "fg_Ligacao": false,
        "fg_Conexao": true,
        "fg_Autoriza_Entrega_Contrato_Fatura": true,
        "inscricaoEstadual": "4534534535",
        "inscricaoMunicipal": "356546",
        "fg_Altera_Carga_Consumo": true,
        "fg_Distancia_Rede_150_Metros": true,
        "cd_Categoria_Existente": 1,
        "cd_Categoria_Cadastrada": 1,
        "cd_Categoria_Escolhida": 1
    },
    "cliente": {
        "tipoPessoa": 2,
        "nomeCompletoCliente": "Jose Silva",
        "nomeCliente": "Jose",
        "sobrenomeCliente": "Silva",
        "cpf": "84763525678",
        "cnpj": "",
        "dataNascimento": "1990-09-06T18:39:35.502Z",
        "telefone": "19983765345",
        "celular": "19998376546",
        "email": "teste@teste.com",
        "clienteNumeroPN": "715245676",
        "rg" : "123456"
    }
}


```

</p>
</details>

*FALTA PRINT FINALIZAR PROJETO*

*Posteriormente conferimos na tabela (xi_gera_solicitacao) para verificar se a solicitac foi criada*

*FALTA PRINT SOLICITAC*



##  2.0 Solicitação dos Dados da Linha 

## 3.0 Análise da Interferência 

## 3.1 Anexar Arquivos 

## 4.0 Fiscalização da Interferência 
  














🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F80%20%2D%20Utiliza%C3%A7%C3%A3o%20de%20Faixas%20de%20Servid%C3%A3o%20para%20Linhas%20de%20Subtransmiss%C3%A3o&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)

______________________________________________________________________________
