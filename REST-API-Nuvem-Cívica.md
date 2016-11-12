O "Vamos Saúde" opera sobre as APIs REST da Nuvem Cívica do Tribunal de Contas da União. A documentação dessas APIs pode ser consultada nos seguintes links:
- [Documentação Swagger dos dados abertos de saúde](http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/mapa-da-saude/v2/api-docs#!)
- [Documentação da REST API do Metamodelo da Nuvem Cívica](https://github.com/AppCivicoPlataforma/AppCivico)
- [Documentação Swagger do Metamodelo](http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs)

As APIS estão acessíveis a partir das seguintes URLs:
- Metamodelo: {{urlMetamodelo}} = http://mobile-aceite.tcu.gov.br/appCivicoRS/rest  
- Mapa da saúde: {{urlMapaDaSaude}} = http://mobile-aceite.tcu.gov.br/mapa-da-saude/rest/

As seguintes variáveis são utilizadas nas chamadas dos serviços das APIs:
- {{appIdentifier}}: identificador do aplicativo. O "Vamos Saúde" é o aplicativo 348.
- {{nomeUsuario}}: nome do usuário na Nuvem Cívica.
- {{emailUsuario}}: e-mail do usuário na Nuvem Cívica.
- {{senhaUsuario}}: senha do usuário para autenticação da Nuvem Cívica.
- {{appToken}}: token de autorização de acesso para utilização em todas as requisições que requeiram autenticação.
- {{codUnidade}}: código de identificação de estabelecimentos de saúde.
- {{latitude}}: query parameter especificando a latitude do ponto central da consulta a estabelecimentos de saúde.
- {{longitude}}: query parameter especificando a longitude do ponto central da consulta a estabelecimentos de saúde.
- {{raio}}: query parameter especificando o raio a partir ponto central da consulta a estabelecimentos de saúde.
- {{texto}}: query parameter especificando texto para busca textual livre sobre os dados contidos na descrição completa do estabelecimento, como por exemplo: especialidades, serviços e profissionais.
- {{categoria}}: query parameter para filtrar os estabelecimentos de saúde por categorias específicas. São elas: hospital, posto de saúde, urgência, samu, farmácia, clínica, consultório, laboratório, apoio à saúde, atenção específica, unidade administrativa, atendimento domiciliar. Apenas uma categoria pode ser pesquisada por vez.
- {{idTipoObjeto}}
	 - 87 = Pessoa
	 - 100 = Estabelecimento de saúde
- {{idTipoPostagem}}
  - 220 = Estabelecimentos de saúde favoritos
	- 
- {{idPostagem}}
- {{idPostagemConteudo}}

# REGISTRO DE NOVOS USUÁRIOS

## Validação do telefone utilizando API gratuita

A confirmação do número do telefone permite garantir a real existência do usuário sem, contudo, comprometer sua privacidade na avaliação da qualidade do atendimento dos estabelecimentos de saúde. Isto garantirá maior liberdade na manifestação de opiniões, especialmente nos feedbacks e nas avaliações.

## Cadastro da pessoa na Nuvem Cívica

Para resguardar a privacidade dos usuários, os dados de autenticação de acesso à Nuvem Cívica serão definidos de forma a permitir a rastreabilidade do acesso sem, contudo, identificar o cidadão.

Dessa forma:
- nomeUsuario: SHA1 gerado sobre o número do telefone do usuário. Exemplo: "0e99e77ab5a265bbcbed6df555cebdb92fa8e383"
- email: nomeUsuario + @vamossaude.com.br. Exemplo: "0e99e77ab5a265bbcbed6df555cebdb92fa8e383@vamossaude.com.br"
- senha: gerada aleatoriamente pela API gratuita de validação do telefone.

- Endpoint: POST {{urlMetamodelo}}/pessoas
- Request headers:
  - Nenhum
- Request body:
```json
{
  "nomeUsuario": {{nomeUsuario}},
  "email": {{emailUsuario}},
  "senha": {{senhaUsuario}}
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/pessoas/{{idPessoa}}
- Response body:
  - Nenhum
```

# AUTENTICAÇÃO DE ACESSO

- Endpoint: GET {{urlMetamodelo}}/pessoas/autenticar
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - email: {{emailUsuario}}
  - senha: {{senhaUsuario}}
- Request body:
  - Nenhum
- Response body:
  - Nenhum
- Response headers:
  - appToken: {{appToken}} = token de autorização de acesso para utilização em todas as requisições que requeiram autenticação

# LOCALIZAÇÃO DE ESTABELECIMENTOS DE SAÚDE

## Consulta de estabelecimentos por coordenadas e texto livre

Esta consulta será a utilizada para todas as recuperações de estabelecimentos, incluindo:
- Consulta por coordenadas, incluindo latitude, longitude e raio
- Consulta na descrição completa do estabelecimento:
  - Consulta por texto livre
  - Consulta por especialidades
  - Consulta por outras tags
- Consulta pela categoria do estabelecimento:
  - Consulta por categoria

- Endpoint: GET {{urlMapaDaSaude}}/estabelecimentos/latitude/{{latitude}}/longitude/{{longitude}}/raio/{{raio}}?texto={{texto}}&categoria={{categoria}}
- Query parameters:
	- {{latitude}}: query parameter especificando a latitude do ponto central da consulta a estabelecimentos de saúde.
	- {{longitude}}: query parameter especificando a longitude do ponto central da consulta a estabelecimentos de saúde.
	- {{raio}}: query parameter especificando o raio a partir ponto central da consulta a estabelecimentos de saúde.
	- {{texto}}: query parameter especificando texto para busca textual livre sobre os dados contidos na descrição completa do estabelecimento, como por exemplo: especialidades, serviços e profissionais.
	- {{categoria}}: query parameter para filtrar os estabelecimentos de saúde por categorias específicas. São elas: hospital, posto de saúde, urgência, samu, farmácia, clínica, consultório, laboratório, apoio à saúde, atenção específica, unidade administrativa, atendimento domiciliar. Apenas uma categoria pode ser pesquisada por vez.
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
[
  {
    "codCnes": 2778718,
    "codUnidade": "4314902778718",
    "codIbge": 431490,
    "cnpj": "00000000000000",
    "nomeFantasia": "HPS",
    "natureza": "Administração Direta da Saúde",
    "tipoUnidade": "PRONTO SOCORRO",
    "esferaAdministrativa": "Municipal",
    "vinculoSus": "Sim",
    "retencao": "Unidade Pública",
    "fluxoClientela": "Atendimento de demanda espontânea e referenciada",
    "origemGeografica": "CNES_GEO",
    "temAtendimentoUrgencia": "Sim",
    "temAtendimentoAmbulatorial": "Sim",
    "temCentroCirurgico": "Sim",
    "temObstetra": "Não",
    "temNeoNatal": "Não",
    "temDialise": "Não",
    "descricaoCompleta": "HPS  ADMINISTRACAO DIRETA DA SAUDE (MS,SES e SMS) TERAPIA NUTRICIONAL QUEIMADOS UNIDADE TERAPIA INTENSIVA TERAPIA NUTRICIONAL TRANSPLANTES UNIDADE TERAPIA INTENSIVA UNIDADE TERAPIA INTENSIVA TRANSPLANTES QUEIMADOS TRANSPLANTES TRAUMATO-ORTOPEDIA VIDEOCIRURGIAS   DIAGNOSTICA EXAMES IMUNOHEMATOLOGICOS OPM QUEIMADOS  FISIOTERAPEUTICANEUROLOGIA  FISIOTERAPEUTICA QUEIMADOS ENTERAL  PARENTERAL  PSICOSSOCIAL DOACAO CAPTACAO ORGAOS TECIDOS FARMACIA HOSPITALAR ENTERAL DO APARELHO DIGESTIVO EXAMES MICROBIOLOGICOS EXAMES HORMONAIS EXAME  ELETROCARDIOGRAFICO DO APARELHO RESPIRATORIO  DOENCAS DAS VIAS AEREAS INFERIORES  UROANALISE MEDICINA TRANSFUSIONAL  FISIOTERAPEUTICA CARDIOVASCULARES PNEUMOFUNCI  CIRURGICOAPARELHO VISAO  FISIOTERAPEUTICA OFTALMOLOGIA CIRURGICA  FISIOTERAPEUTICA ALTERACOES ONCOLOGICAS  QUEIMADOS  OPM ODONTOLOGIA TOMOGRAFIA COMPUTADORIZADA FISTULA ARTERIOVENOSA COM ENXERTO  CIRURGIA BUCOMAXILOFACIAL  FISIOTERAPEUTICA NAS DISFUNCOES MUSCULO ESQUELET EXAMES COPROLOGICOS  TRAUMATOLOGIA ORTOPEDIA URGENCIA EXAMES SOROLOGICOS IMUNOLOGICOS EXAMES BIOQUIMICOS FISTULA ARTERIOVENOSA SEM ENXERTO EXAMES TOXICOLOGICOS MONITORIZACAO TERAPEUTICA  CLINICOAPARELHO VISAO ULTRASONOGRAFIA OFTALMOLOGIA RADIOLOGIA ABORDAGEM  FUMANTE   HEMOTERAPIA ENTERAL  PARENTERAL HEMOTERAPIA EXAMES HEMATOLOGICOS HEMOSTASIA    MEDICO NEUROLOGISTA  MEDICO EM RADIOLOGIA E DIAGNOSTICO POR IMAGEM  MEDICO DO TRABALHO  MEDICO INFECTOLOGISTA  CIRURGIAO DENTISTA - TRAUMATOLOGISTA BUCOMAXILOFACIAL  MEDICO CARDIOLOGISTA  ENFERMEIRO  MEDICO CLINICO  MEDICO FISIATRA  MEDICO NEUROCIRURGIAO  MEDICO EM ENDOSCOPIA  002231 ENFERMEIRO DE TERAPIA INTENSIVA  MEDICO OFTALMOLOGISTA  MEDICO HEMOTERAPEUTA  MEDICO EM CIRURGIA VASCULAR  MEDICO CIRURGIAO CARDIOVASCULAR  MEDICO OTORRINOLARINGOLOGISTA  FISIOTERAPEUTA GERAL  MEDICO ORTOPEDISTA E TRAUMATOLOGISTA  FISIOTERAPEUTA OSTEOPATA  FARMACEUTICO  MEDICO PEDIATRA  MEDICO ANESTESIOLOGISTA  MEDICO EM MEDICINA INTENSIVA  MEDICO NEFROLOGISTA  NUTRICIONISTA  MEDICO PSIQUIATRA  MEDICO CIRURGIAO PLASTICO  MEDICO PNEUMOLOGISTA  FARMACEUTICO ANALISTA CLINICO  MEDICO CIRURGIAO GERAL  ",
    "tipoUnidadeCnes": "PRONTO SOCORRO GERAL",
    "categoriaUnidade": "URGÊNCIA",
    "logradouro": "LARGO THEODORO HERLTZ",
    "numero": "S/N",
    "bairro": "BOM FIM",
    "cidade": "PORTO ALEGRE",
    "uf": "RS",
    "cep": "90040194",
    "turnoAtendimento": "Atendimento contínuo de 24 horas/ dia (plantão: inclui sábados, domingos e feriados).",
    "lat": -30.0277,
    "long": -51.22873
  }
]
```

## Consulta de estabelecimentos por código

- Endpoint: GET {{urlMapaDaSaude}}/estabelecimentos/{{codUnidade}}
- Query parameters:
  - Nenhum
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
  "codCnes": 2778718,
  "codUnidade": "4314902778718",
  "codIbge": 431490,
  "cnpj": "00000000000000",
  "nomeFantasia": "HPS",
  "natureza": "Administração Direta da Saúde",
  "tipoUnidade": "PRONTO SOCORRO",
  "esferaAdministrativa": "Municipal",
  "vinculoSus": "Sim",
  "retencao": "Unidade Pública",
  "fluxoClientela": "Atendimento de demanda espontânea e referenciada",
  "origemGeografica": "CNES_GEO",
  "temAtendimentoUrgencia": "Sim",
  "temAtendimentoAmbulatorial": "Sim",
  "temCentroCirurgico": "Sim",
  "temObstetra": "Não",
  "temNeoNatal": "Não",
  "temDialise": "Não",
  "descricaoCompleta": "HPS  ADMINISTRACAO DIRETA DA SAUDE (MS,SES e SMS) TERAPIA NUTRICIONAL QUEIMADOS UNIDADE TERAPIA INTENSIVA TERAPIA NUTRICIONAL TRANSPLANTES UNIDADE TERAPIA INTENSIVA UNIDADE TERAPIA INTENSIVA TRANSPLANTES QUEIMADOS TRANSPLANTES TRAUMATO-ORTOPEDIA VIDEOCIRURGIAS   DIAGNOSTICA EXAMES IMUNOHEMATOLOGICOS OPM QUEIMADOS  FISIOTERAPEUTICANEUROLOGIA  FISIOTERAPEUTICA QUEIMADOS ENTERAL  PARENTERAL  PSICOSSOCIAL DOACAO CAPTACAO ORGAOS TECIDOS FARMACIA HOSPITALAR ENTERAL DO APARELHO DIGESTIVO EXAMES MICROBIOLOGICOS EXAMES HORMONAIS EXAME  ELETROCARDIOGRAFICO DO APARELHO RESPIRATORIO  DOENCAS DAS VIAS AEREAS INFERIORES  UROANALISE MEDICINA TRANSFUSIONAL  FISIOTERAPEUTICA CARDIOVASCULARES PNEUMOFUNCI  CIRURGICOAPARELHO VISAO  FISIOTERAPEUTICA OFTALMOLOGIA CIRURGICA  FISIOTERAPEUTICA ALTERACOES ONCOLOGICAS  QUEIMADOS  OPM ODONTOLOGIA TOMOGRAFIA COMPUTADORIZADA FISTULA ARTERIOVENOSA COM ENXERTO  CIRURGIA BUCOMAXILOFACIAL  FISIOTERAPEUTICA NAS DISFUNCOES MUSCULO ESQUELET EXAMES COPROLOGICOS  TRAUMATOLOGIA ORTOPEDIA URGENCIA EXAMES SOROLOGICOS IMUNOLOGICOS EXAMES BIOQUIMICOS FISTULA ARTERIOVENOSA SEM ENXERTO EXAMES TOXICOLOGICOS MONITORIZACAO TERAPEUTICA  CLINICOAPARELHO VISAO ULTRASONOGRAFIA OFTALMOLOGIA RADIOLOGIA ABORDAGEM  FUMANTE   HEMOTERAPIA ENTERAL  PARENTERAL HEMOTERAPIA EXAMES HEMATOLOGICOS HEMOSTASIA    MEDICO NEUROLOGISTA  MEDICO EM RADIOLOGIA E DIAGNOSTICO POR IMAGEM  MEDICO DO TRABALHO  MEDICO INFECTOLOGISTA  CIRURGIAO DENTISTA - TRAUMATOLOGISTA BUCOMAXILOFACIAL  MEDICO CARDIOLOGISTA  ENFERMEIRO  MEDICO CLINICO  MEDICO FISIATRA  MEDICO NEUROCIRURGIAO  MEDICO EM ENDOSCOPIA  002231 ENFERMEIRO DE TERAPIA INTENSIVA  MEDICO OFTALMOLOGISTA  MEDICO HEMOTERAPEUTA  MEDICO EM CIRURGIA VASCULAR  MEDICO CIRURGIAO CARDIOVASCULAR  MEDICO OTORRINOLARINGOLOGISTA  FISIOTERAPEUTA GERAL  MEDICO ORTOPEDISTA E TRAUMATOLOGISTA  FISIOTERAPEUTA OSTEOPATA  FARMACEUTICO  MEDICO PEDIATRA  MEDICO ANESTESIOLOGISTA  MEDICO EM MEDICINA INTENSIVA  MEDICO NEFROLOGISTA  NUTRICIONISTA  MEDICO PSIQUIATRA  MEDICO CIRURGIAO PLASTICO  MEDICO PNEUMOLOGISTA  FARMACEUTICO ANALISTA CLINICO  MEDICO CIRURGIAO GERAL  ",
  "tipoUnidadeCnes": "PRONTO SOCORRO GERAL",
  "categoriaUnidade": "URGÊNCIA",
  "logradouro": "LARGO THEODORO HERLTZ",
  "numero": "S/N",
  "bairro": "BOM FIM",
  "cidade": "PORTO ALEGRE",
  "uf": "RS",
  "cep": "90040194",
  "turnoAtendimento": "Atendimento contínuo de 24 horas/ dia (plantão: inclui sábados, domingos e feriados).",
  "lat": -30.0277,
  "long": -51.22873
}
```

## Consulta de profissionais do estabelecimento

- Endpoint: GET {{urlMapaDaSaude}}/profissionais/unidade/{{codUnidade}}
- Query parameters:
  - Nenhum
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
[
  {
    "descricaoAtividadeProfissional": "MEDICO ANESTESIOLOGISTA ",
    "quantidadeProfissionais": 24
  },
  {
    "descricaoAtividadeProfissional": "MEDICO CARDIOLOGISTA ",
    "quantidadeProfissionais": 13
  }
]
```

## Consulta de especialidades do estabelecimento

- Endpoint: GET {{urlMapaDaSaude}}/especialidades/unidade/{{codUnidade}}
- Query parameters:
  - Nenhum
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
[
  {
    "descricaoHabilitacao": "QUEIMADOS",
    "descricaoGrupo": "CENTRO DE REFERENCIA EM ASSISTENCIA A QUEIMADOS - MEDIA COMPLEXIDADE"
  },
  {
    "descricaoHabilitacao": "QUEIMADOS",
    "descricaoGrupo": "CENTRO DE REFERENCIA EM ASSISTENCIA A QUEIMADOS - ALTA COMPLEXIDADE"
  }
]
```

## Consulta de serviços especializados oferecidos pelo estabelecimento

- Endpoint: GET {{urlMapaDaSaude}}/servicos/unidade/{{codUnidade}}
- Query parameters:
  - Nenhum
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
[
  {
    "descricaoClassificacaoServico": "CIRURGIA VASCULAR",
    "descricao": "FISTULA ARTERIOVENOSA SEM ENXERTO"
  },
  {
    "descricaoClassificacaoServico": "CIRURGIA VASCULAR",
    "descricao": "FISTULA ARTERIOVENOSA COM ENXERTO"
  },
  {
    "descricaoClassificacaoServico": "SERVICO DE ATENCAO EM SAUDE BUCAL",
    "descricao": "CIRURGIA BUCOMAXILOFACIAL"
  }
 ]
```

# REGISTRO DE ESTABELECIMENTOS DE SAÚDE FAVORITOS

## Pré-Requisitos

### Cadastro do tipo de objeto pessoa

- Endpoint: POST {{urlMetamodelo}}/tipos-objeto
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "descricao": "pessoa",
  "ownerTabelaObjeto": "app_civico",
  "tabelaObjeto": "pessoa"
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/tipos-objeto/{{idTipoObjeto}}
- Response body:
  - Nenhum

### Consulta do tipo de objeto pessoa

- Endpoint: GET {{urlMetamodelo}}/tipos-objeto/{{idTipoObjeto}}
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
  "cod": 87,
  "descricao": "pessoa",
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-objeto/87"
    }
  ]
}
```

### Cadastro do tipo de postagem de estabelecimento de saúde favorito

- Endpoint: POST {{urlMetamodelo}}/tipos-postagem
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "codAplicativo": {{appIdentifier}},
  "codTipoObjetoDestino": 87,
  "descricao": "estabelecimento de saúde favorito",
  "textoFormatoJson": "Armazena o código dos estabelecimento de saúde que o usuário definiu como favorito. Formato do JSON: {\"codUnidade\": {codUnidade}}"
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/tipos-postagem/{{idTipoPostagem}}
- Response body:
  - Nenhum

### Consulta de tipo de postagem de estabelecimento de saúde favorito

- Endpoint: GET {{urlMetamodelo}}/tipos-postagem/{{idTipoPostagem}}
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
  "cod": 220,
  "descricao": "estabelecimentos de saúde favoritos",
  "textoFormatoJson": "Armazena o código dos estabelecimento de saúde que o usuário definiu como favorito. Formato do JSON: {\"codUnidade\": {codUnidade}}",
  "dataHoraCriacao": "2016-10-16T03:10:45BRST",
  "codTipoObjetoDestino": 87,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/220"
    },
    {
      "rel": "aplicativo",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/{{appIdentifier}}"
    }
  ]
}
```

## Criação da postagem

- Endpoint: POST {{urlMetamodelo}}/postagens
- Request headers
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "autor":
  {
    "codPessoa": {{idPessoa}}
  },
  "tipo":
  {
    "codTipoPostagem": 220
  }
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{idPostagem}}
- Response body:
  - Nenhum

## Criação do conteúdo da postagem

- Endpoint: POST /postagens/{{idPostagem}}/conteudos
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "JSON": "{\"codUnidade\": \"4314902237601\"}" // Hospital de Clínicas
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{idPostagem}}/conteudo/{{idPostagemConteudo}}
- Response body:
  - Nenhum

## Consulta da postagem dos favoritos contendo os ids dos favoritos

- Endpoint: GET {{urlMetamodelo}}/postagens?codAplicativo={{codAplicativo}}&codAutor={{idPessoa}}&codTiposPostagem=220
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
    "codPostagem": 2087,
    "dataHoraPostagem": "2016-10-17T19:00:55BRST",
    "codAutor": 1744,
    "conteudos": [
        {
            "codConteudoPostagem": 1928,
            "links": [
                {
                    "rel": "detalhe",
                    "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/2087/conteudos/1928"
                }
            ]
        },
        {
            "codConteudoPostagem": 1934,
            "links": [
                {
                    "rel": "detalhe",
                    "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/2087/conteudos/1934"
                }
            ]
        }
    ],
    "codTipoPostagem": 220,
    "links": [
        {
            "rel": "self",
            "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/2087"
        }
    ]
}
```

## Consulta dos conteúdos da postagem contendo os ids dos favoritos

- Endpoint: GET {{urlMetamodelo}}/postagens/{{codPostagem}}/conteudos/{{codPostagemConteudo}}
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
  "codConteudoPost": 1928,
  "postagem": {
    "codPostagem": 2087,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/2087"
      }
    ]
  },
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/2087/conteudos/1928"
    }
  ],
  "JSON": "{\"codUnidade\": \"4314902265052\"}"
}
```

## Exclusão de um favorito

- Endpoint: DELETE {{urlMetamodelo}}/postagens/{{codPostagem}}/conteudos/{{codPostagemConteudo}}
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
  - Nenhum

## Exclusão de todos os favoritos

- Endpoint: DELETE {{urlMetamodelo}}/postagens/{{codPostagem}}
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
  - Nenhum

# REGISTRO DE ATENDIMENTOS EM ESTABELECIMENTOS DE SAÚDE

## Pré-Requisitos

### Consulta de tipo de objeto estabelecimento de saúde

- Endpoint: GET /tipos-objeto/100
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
  "cod": 100,
  "descricao": "Estabelecimento de saúde",
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-objeto/100"
    }
  ]
}
```
### Cadastro do tipo de postagem de atendimento em estabelecimento de saúde

- Endpoint: POST /tipos-postagem
- Request headers:
  - appToken: ???
- Request body:
```json
{
  "codAplicativo": {{appIdentifier}},
  "codTipoObjetoDestino": 100,
  "descricao": "atendimento em estabelecimento de saúde",
  "textoFormatoJson": "Armazena os atendimentos registrados pelas pessoas quando chegam aos estabelecimento de saúde. Formato do JSON: {...}"
}
```
- Response headers:
  - Location: URI do objeto criado
- Response body:
  - Nenhum

### Consulta de tipo de postagem de atendimento em estabelecimento de saúde

- Endpoint: GET /tipos-postagem/221
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
  "cod": 221,
  "descricao": "atendimento em estabelecimento de saúde",
  "textoFormatoJson": "Armazena os atendimentos registrados pelas pessoas quando chegam aos estabelecimento de saúde. Formato do JSON: {...}",
  "dataHoraCriacao": "2016-10-16T03:12:09BRST",
  "codTipoObjetoDestino": 100,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/221"
    },
    {
      "rel": "aplicativo",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/{{appIdentifier}}"
    }
  ]
}
```

## Criação da postagem de atendimento

- Endpoint: POST /postagens/conteudos
- Request headers:
  - appIdentifier: ???
  - appToken: ???
- Request body:
```json
{
  "conteudo": {
    "JSON": "{ \"codUnidade\": \"String\", \"dispositivoModelo\": \"SM-G900MD\", \"dispositivoMarca\": \"Samsung\", \"dispositivoSisOp\": \"Android\", \"dispositivoSisOpVersao\": \"6.0.1\" }"
  },
  "postagem": {
    "autor": {
      "codPessoa": {{currentUser}}
    },
    "latitude": -30.036588,
    "longitude": -51.209567,
    "tipo": {
      "codTipoPostagem": 221
    }
  }
}
```
- Response headers:
  - Location: /postagens/{{codAtendimento}}/conteudos/{{codConteudo}}
- Response body:
  - Nenhum

## Criação do conteúdo da postagem de checkin

- Endpoint: POST /postagens/{{codAtendimento}}/conteudos
- Request headers:
  - appIdentifier: ???
  - appToken: ???
- Request body:
```json
{
  "JSON": "{ \"descricao\": \"check-in\", \"checkInMetodo\": \"georef|gps|manual\", \"timestamp\": \"{{currentTime}}\", \"latitude\": -30.036588, \"longitude\": -51.209567 }"
}
```
- Response headers:
  - Location: /postagens/{{codAtendimento}}/conteudos/{{codConteudo}}
- Response body:
  - Nenhum

## Criação do conteúdo da postagem de etapa

- Endpoint: POST /postagens/{{codAtendimento}}/conteudos
- Request headers:
  - appIdentifier: ???
  - appToken: ???
- Request body:
```json
{
  "JSON": "{ \"descricao\": \"teste\", \"timestamp\": \"{{currentTime}}\" }"
}
```
- Response headers:
  - Location: /postagens/{{codAtendimento}}/conteudos/{{codConteudo}}
- Response body:
  - Nenhum

## Criação do conteúdo da postagem de checkout

- Endpoint: POST /postagens/{{codAtendimento}}/conteudos
- Request headers:
  - appIdentifier: ???
  - appToken: ???
- Request body:
```json
{
  "JSON": "{ \"descricao\": \"check-out\", \"checkOutMetodo\": \"georef|gps|manual\", \"timestamp\": \"{{currentTime}}\", \"latitude\": -30.036588, \"longitude\": -51.209567 }"
}
```
- Response headers:
  - Location: /postagens/{{codAtendimento}}/conteudos/{{codConteudo}}
- Response body:
  - Nenhum

# REGISTRO DE FEEDBACKS SOBRE ESTABELECIMENTOS DE SAÚDE

## Criação da postagem de feedback negativo (reclamação)

Criação da postagem de feedback negativo com conteúdo inicial 
Endpoint: POST /postagens/conteudos
- Request headers: 
     - appToken: ???
     - appIdentifier: {{appIdentifier}}
- Request body:
```json
{
  "conteudo": {
    "JSON": "{\"comentario\": \”Posto de saúde possui diversos problemas de infraestrutura. O tempo de espera é muito longo e as acomodações são muit ruins.\”,\”timestampComentario\": "2016-10-17 19:02:21”}”
  },
  "postagem": {
    "autor": {
      "codPessoa": 1744
    },
    "postagemRelacionada": {
      "codPostagem": ???
    },
    "tipo": {
      "codTipoPostagem": 223
    }
  }
}
```
* Response headers:
    * Location: URI do objeto criado
* Response body:
    * Nenhum

Endpoint: GET postagens/??? Request headers: appToken: ???
- Request body: 
     - Nenhum
- Response headers: 
     - Nenhum 
- Response body:
```json
{
    "codPostagem": ???,
    "dataHoraPostagem": "2016-10-15T15:06:32BRT",
    "codAutor": 1744,
    "conteudos": [
        {
            "codConteudoPostagem": ???,
            "links": [
                {
                    "rel": "detalhe",
                    "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1694/conteudos/1569"
                }
            ]
        }
    ],
    "codObjetoDestino": 4314902237601,
    "codTipoObjetoDestino": 85,
    "codTipoPostagem": 223,
    "latitude": -30.036588,
    "longitude": -51.209567,
    "links": [
        {
            "rel": "self",
            "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/?????????”
        }
    ]
}
```
Consulta dos conteúdos da postagem
Endpoint: GET /postagens/???/conteudos/??? 
- Request headers:
     - appToken: ???
- Request body:
     - Nenhum 
- Response headers:
     - Nenhum 
- Response body:
```json
{
    "codConteudoPost": ???,
    "postagem": {
        "codPostagem": ???,
        "links": [
            {
                "rel": "self",
                "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/?????????????”
            }
        ]
    },
    "links": [
        {
            "rel": "self",
            "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/??????????/conteudos/?????????”
        }
    ],
    "JSON": "{\"codUnidade\": \"4314902237601\"}"
}
```


- Esta postagem deve estar relacionada à postagem de atendimento.
- Avaliar a possibilidade de relacionar esse tipo de postagem a um grupo de usuários (gestor do estabelecimento de saúde), com envio de notificação.

## Criação da postagem de feedback positivo (elogio)

Criação de postagem de feedback positivo com conteúdo inicial
Endpoint: POST /postagens/conteudos
- Request headers
     - appToken: ??? 
     - appIdentifier: {{appIdentifier}}
- Request body:
```json
{
  "conteudo": {
    "JSON": "{\"comentario\": \"Excelente posto de saúde! Parabéns\",\"timestampComentario\": "2016-10-17 18:45:00"}"
  },
  "postagem": {
    "autor": {
      "codPessoa": 1744
    },
    "postagemRelacionada": {
      "codPostagem": ??? //alguma de atendimentos
    },
    "tipo": {
      "codTipoPostagem": 222
    }
  }
}
```
* Response headers:
    * Location: URI do objeto criado
* Response body:
    * Nenhum

Endpoint: GET postagens/???
- Request headers:
     - appToken: ???
- Request body:
     - Nenhum
- Response headers:
     - Nenhum
- Response body:
```json
{
    "codPostagem": 1694,
    "dataHoraPostagem": "2016-10-15T15:06:32BRT",
    "codAutor": 1744,
    "conteudos": [
        {
            "codConteudoPostagem": 1569,
            "links": [
                {
                    "rel": "detalhe",
                    "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1694/conteudos/1569"
                }
            ]
        }
    ],
    "codObjetoDestino": 4314902237601,
    "codTipoObjetoDestino": 85,
    "codTipoPostagem": 211,
    "latitude": -30.036588,
    "longitude": -51.209567,
    "links": [
        {
            "rel": "self",
            "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1694"
        }
    ]
}
```

Consulta dos conteúdos da postagem

Endpoint: GET /postagens/???/conteudos/???
- Request headers:
     - appToken: ???
- Request body:
     - Nenhum
- Response headers:
     - Nenhum
- Response body:
```json
{
    "codConteudoPost": 1569,
    "postagem": {
        "codPostagem": 1694,
        "links": [
            {
                "rel": "self",
                "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1694"
            }
        ]
    },
    "links": [
        {
            "rel": "self",
            "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1694/conteudos/1569"
        }
    ],
    "JSON": "{\"codUnidade\": \"4314902237601\"}"
}
```

- Esta postagem deve estar relacionada à postagem de atendimento.
- Avaliar a possibilidade de relacionar esse tipo de postagem a um grupo de usuários (gestor do estabelecimento de saúde), com envio de notificação.

### Cadastrar imagem em conteúdo postagem (máximo 4MB)

## Criação da postagem de feedback negativo (reclamação)

Criação da postagem de feedback negativo com conteúdo inicial 
Endpoint: POST postagens/{codPostagem}/conteudos/{codConteudo}/conteudoBinario
- Request headers: 
     - appToken: ???
- Request body:
```json
 /////////codConteudo
////codPostagem
/////colocar imagem (unknown yet)
```
* Response headers:
    * Location: URI do objeto criado
* Response body:
    * Nenhum

## Pré-Requisitos

### Cadastro do tipo de postagem de feedback positivo

- Endpoint: POST /tipos-postagem
- Request headers:
  - appToken: ???
- Request body:
```json
{
  "codAplicativo": {{appIdentifier}},
  "codTipoObjetoDestino": 100,
  "descricao": "feedback positivo para estabelecimento de saúde",
  "textoFormatoJson": "Armazena os feedbacks positivos registrados pelas pessoas durante os atendimentos que recebem em um estabelecimento de saúde. Formato do JSON: {...}"
}
```
- Response headers:
  - Location: URI do objeto criado
- Response body:
  - Nenhum

### Consulta de tipo de postagem de feedback positivo

- Endpoint: GET /tipos-postagem/218
- Request headers:
  - Nenhum
- Response body:
```json
{
  "cod": 222,
  "descricao": "feedback positivo para estabelecimento de saúde",
  "textoFormatoJson": "Armazena os feedbacks positivos registrados pelas pessoas durante os atendimentos que recebem em um estabelecimento de saúde. Formato do JSON: {...}",
  "dataHoraCriacao": "2016-10-16T03:15:38BRST",
  "codTipoObjetoDestino": 100,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/222"
    },
    {
      "rel": "aplicativo",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/{{appIdentifier}}"
    }
  ]
}
```

### Cadastro do tipo de postagem de feedback negativo

- Endpoint: POST /tipos-postagem
- Request headers:
  - appToken: ???
- Request body:
```json
{
  "codAplicativo": {{appIdentifier}},
  "codTipoObjetoDestino": 100,
  "descricao": "feedback negativo para estabelecimento de saúde",
  "textoFormatoJson": "Armazena os feedbacks negativos registrados pelas pessoas durante os atendimentos que recebem em um estabelecimento de saúde. Formato do JSON: {...}"
}
```
- Response headers:
  - Location: URI do objeto criado
- Response body:
  - Nenhum

### Consulta de tipo de postagem de feedback negativo

- Endpoint: GET /tipos-postagem/218
- Request headers:
  - Nenhum
- Response body:
```json
{
  "cod": 223,
  "descricao": "feedback negativo para estabelecimento de saúde",
  "textoFormatoJson": "Armazena os feedbacks negativos registrados pelas pessoas durante os atendimentos que recebem em um estabelecimento de saúde. Formato do JSON: {...}",
  "dataHoraCriacao": "2016-10-16T03:17:31BRST",
  "codTipoObjetoDestino": 100,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/223"
    },
    {
      "rel": "aplicativo",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/{{appIdentifier}}"
    }
  ]
}
```

# QUESTIONÁRIOS DE AVALIAÇÃO DE ATENDIMENTOS

## Registro das respostas a um questionário de avaliação de atendimento em estabelecimento de saúde

- Avaliar a possibilidade de relacionar esse tipo de postagem a um grupo de usuários (gestor do estabelecimento de saúde), com envio de notificação.

## Recuperar um questionário de avaliação para um atendimento

- Endpoint: GET /atendimentos/{idAtendimento}/questionario
- Requer autenticação: sim
- Response:
```json
{
  "idQuestionario": int,
  "perguntas":
  [
    {
      "idPergunta":17,
      "enunciado":"string",
      "tipo":"ES|EM|TL|EV", // ES=Escolha Simples, EM=Escolha Múltipla, TL=Texto Livre, EV=Escala de Valores
      "proximasPerguntas":
      [
        {
          "condicao":true,
          "idProximaPergunta":18
        }
      ]
    },
    {
      "idPergunta":18,
      "enunciado":"De 1 a 5, sendo 1 muito ruim e 5 muito bom, qual sua opinião sobre as condições de limpeza do estabelecimento",
      "tipo":"EV",
      "minimo":1,
      "maximo":5,
      "proximasPerguntas": // As condições são avaliadas na sequência, logo, a última sendo true funciona como "else" ou "default"
      [
        {
          "idCondicao":1,
          "condicao":"resposta<3",
          "idProximaPergunta":19
        },
        {
          "idCondicao":2,
          "condicao":"resposta>3",
          "idProximaPergunta":20
        },
        {
          "idCondicao":3,
          "condicao":true,
          "idProximaPergunta":26
        }
      ]
    },
    {
      "idPergunta":19,
      "enunciado":"Indique a especialidade do médico que o atendeu",
      "tipo":"ES",
      "opcoes":
      [
        {
          "idOpcao":1,
          "rotulo":"1",
          "descricao":"MEDICO DO TRABALHO"
        },
        {
          "idOpcao":2,
          "rotulo":"2",
          "descricao":"MEDICO INFECTOLOGISTA"
        },
        {
          "idOpcao":3,
          "rotulo":"3",
          "descricao":"CIRURGIAO DENTISTA - TRAUMATOLOGISTA BUCOMAXILOFACIAL"
        },
        {
          "idOpcao":4,
          "rotulo":"4",
          "descricao":"MEDICO CARDIOLOGISTA"
        },
        {
          "idOpcao":5,
          "rotulo":"5",
          "descricao":"MEDICO CLINICO"
        },
        {
          "idOpcao":6,
          "rotulo":"6",
          "descricao":"MEDICO FISIATRA"
        },
        {
          "idOpcao":7,
          "rotulo":"7",
          "descricao":"MEDICO NEUROCIRURGIAO"
        },
        {
          "idOpcao":8,
          "rotulo":"8",
          "descricao":"MEDICO EM ENDOSCOPIA" 
        }
      ],
      "proximasPerguntas":
      [
        {
          "condicao":"resposta=2",
          "idProximaPergunta":22
        },
        {
          "condicao":"resposta=7",
          "idProximaPergunta":23
        },
        {
          "condicao":true,
          "idProximaPergunta":24
        }
      ]
    },
    {
      "idPergunta":20,
      "enunciado":"Indique as 3 coisas que você mais gostou no estabelecimento",
      "tipo":"EM",
      "maxOpcoes":3,
      "opcoes":
      [
        {
          "idOpcao":1,
          "rotulo":"1",
          "descricao":"Limpeza"
        },
        {
          "idOpcao":2,
          "rotulo":"2",
          "descricao":"Localização"
        },
        {
          "idOpcao":3,
          "rotulo":"3",
          "descricao":"Equipe médica"
        },
        {
          "idOpcao":4,
          "rotulo":"4",
          "descricao":"Equipe de enfermagem"
        },
        {
          "idOpcao":5,
          "rotulo":"5",
          "descricao":"Triagem"
        },
        {
          "idOpcao":6,
          "rotulo":"6",
          "descricao":"Equipamentos"
        },
        {
          "idOpcao":7,
          "rotulo":"7",
          "descricao":"Exames"
        }
      ],
      "proximasPerguntas":
      [
        {
          "condicao":"resposta=5",
          "idProximaPergunta":25
        },
        {
          "condicao":true,
          "idProximaPergunta":26
        }
      ]
    },
    {
      "idPergunta":22,
      ...
    },
    {
      "idPergunta":23,
      ...
    },
    {
      "idPergunta":24,
      ...
    },
    {
      "idPergunta":25,
      ...
    },
    {
      "idPergunta":26,
      "enunciado":"Dê sua opinião geral sobre o atendimento",
      "tipo":"TL",
      "maxTexto":300,
      "proximasPerguntas":
      [
      ]
    }
  ]
}
```

## Salvar as respostas a um questionário de avaliação para um atendimento

- Endpoint: POST /atendimentos/{idAtendimento}/avaliacoes
- Requer autenticação: sim
- Response:
```json
{
  "idQuestionario": int,
  "respostas":
  [
    {
      "idPergunta":16,
      ...
    }
  ]
}
```

- Response:
```json
{
  "idAvaliacao": int,
  "timestampAvaliacao":"string",
  "idQuestionario": int,
  "respostas":
  [
    {
      "idPergunta":16,
      ...
    }
  ]
}
```

## Recuperar as avaliações de um atendimento pelo idAtendimento

- Endpoint: GET /atendimentos/{idAtendimento}/avaliacoes
- Requer autenticação: sim

## Recuperar uma avaliação de um atendimento pelo idAtendimento e idAvaliacao

- Endpoint: GET /atendimentos/{idAtendimento}/avaliacoes/{idAvaliacao}
- Requer autenticação: sim

## Pré-requisitos

### Cadastro de questionários de avaliação

Cadastrar
- Tipo de objeto: questionário de avaliação de atendimento em estabelecimento de saúde
- Tipo de postagem: questionário de avaliação de atendimento em estabelecimento de saúde
- Postagem: questionário de avaliação de atendimento em estabelecimento de saúde
- Conteúdos de postagens: perguntas do questionário 

### Cadastro do tipo de postagem de feedback negativo

- Endpoint: POST /tipos-postagem
- Request headers:
  - appToken: ???
- Request body:
```json
{
  "codAplicativo": {{appIdentifier}},
  "codTipoObjetoDestino": 100,
  "descricao": "feedback negativo para estabelecimento de saúde",
  "textoFormatoJson": "Armazena os feedbacks negativos registrados pelas pessoas durante os atendimentos que recebem em um estabelecimento de saúde. Formato do JSON: {...}"
}
```
- Response headers:
  - Location: URI do objeto criado
- Response body:
  - Nenhum

### Consulta de tipo de postagem de feedback negativo

- Endpoint: GET /tipos-postagem/218
- Request headers:
  - Nenhum
- Response body:
```json
{
  "cod": 223,
  "descricao": "feedback negativo para estabelecimento de saúde",
  "textoFormatoJson": "Armazena os feedbacks negativos registrados pelas pessoas durante os atendimentos que recebem em um estabelecimento de saúde. Formato do JSON: {...}",
  "dataHoraCriacao": "2016-10-16T03:17:31BRST",
  "codTipoObjetoDestino": 100,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/223"
    },
    {
      "rel": "aplicativo",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/{{appIdentifier}}"
    }
  ]
}
```

# Agendamento de consultas

## //////////////// Para primeira versão ////////////////

### Criar agendamento (vincula um cliente com um estabelecimento)
- Endpoint: POST /postagens  (No Postman está como "criar agendamento" na pasta "agendamentos")
- Request headers:
  - appToken: Token de autenticação (criado em pessoas/autenticar)
  - appIdentifier: {{appIdentifier}}

- Request body:
```json
{
  "autor": {
    "codPessoa": 1744 // cod do cliente
  },
  "codObjetoDestino": 999, // id do estabelecimento (codUnidade)
  "codTipoObjetoDestino": 100, // estabelecimento = 100
  "latitude": -30.036588,
  "longitude": -51.209567,
  "tipo": {
    "codTipoPostagem": 230 // tipo requisição de agendamento = 230
  }
}
```
- Response headers:
  - Location: URI do objeto criado
- Response body:
  - Nenhum

### Criar requisição de agendamento (Cliente informa o tipo e especialidade do atendimento, conteúdo do postagem anterior)

- Endpoint: POST /postagens/{idPostagem}/conteudos <br>
(idPostagem é o id da postagem criado para o cliente naquele estabelecimento em "criar agendamento") <br>
(No Postman está como "criar requisição de agendamento" na pasta "agendamentos")

- Request headers:
  - appToken: Token de autenticação (criado em pessoas/autenticar)

- Request body:

Detalhes: Ao selecionar o tipo de atendimento:<br>
&nbsp;- se for consulta:<br>
&nbsp; &nbsp; - GET {{url-mapadasaude}}/profissionais/unidade/{{codUnidade}} (cod do estabelecimento)<br>
&nbsp; &nbsp; - tratar para pegar as especialidades dos médicos, psicologos, nutricionistas, etc.<br>
&nbsp; - se for exame:<br>
&nbsp; &nbsp; - GET {{url-mapadasaude}}/servicos/unidade/{{codUnidade}} (cod do estabelecimento)<br>
&nbsp; &nbsp; - tratar para pegar os serviços que o estabelecimento oferece<br>
&nbsp; - colocar as opções para o cliente selecionar, que irá em "especialidadeAtendimento".<br>

```json
{
  "JSON": "{\"tipoAtendimento\": \"consulta|exame\",\"especialidadeAtendimento\": \"Nutricionista\"}"
}
```
- Response headers:
  - Location: URI do objeto criado
- Response body:
  - Nenhum

## //////////////// Até aqui ////////////////

## Registro das solicitações de agendamento de consultas

- Avaliar a possibilidade de relacionar esse tipo de postagem a um grupo de usuários (gestor do estabelecimento de saúde), com envio de notificação.

## Pré-requisitos

### Cadastro de horários disponíveis para agendamento de consultas

- Estas postagens estarão a cargo dos gestores dos estabelecimentos.
- Os horários podem estar relacionados às especialidades.

Cadastrar
- Tipo de objeto: 100 - estabelecimento de saúde
- Tipo de postagem: horários disponíveis para agendamento de consulta
- Postagem: horários disponíveis para agendamento de consulta por especialidade
- Conteúdos de postagens: horários disponíveis para agendamento de consulta naquela especialidade

### Cadastro de solicitações de agendamento de consultas

Cadastrar
- Tipo de objeto: 100 - estabelecimento de saúde
- Tipo de postagem: solicitação de agendamento de consulta em estabelecimento de saúde
- Postagem: solicitação de agendamento de consulta em estabelecimento de saúde
- Conteúdos de postagens: solicitação de agendamento de consulta em estabelecimento de saúde

### Cadastro de resposta a solicitações de agendamento de consultas

Cadastrar
- Tipo de objeto: 100 - estabelecimento de saúde
- Tipo de postagem: resposta a solicitação de agendamento de consulta em estabelecimento de saúde
- Postagem: resposta a solicitação de agendamento de consulta em estabelecimento de saúde
- Conteúdos de postagens: resposta a solicitação de agendamento de consulta em estabelecimento de saúde
