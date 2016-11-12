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
- {{idTipoObjeto}}: identificador do tipo de objeto ao qual estará associada uma postagem
	 - 87 = Pessoa
	 - 100 = Estabelecimento de saúde
- {{idTipoPostagem}}: identificador do tipo de postagem
   - 220 = Estabelecimentos de saúde favoritos
   - 221 = Atendimento em estabelecimento de saúde
   - 222 = Feedback positivo para estabelecimento de saúde
   - 223 = Feedback negativo para estabelecimento de saúde
   - 229 = Questionário de avaliação de atendimento
   - 233 = Questionário de avaliação preenchido
   - 230 = Requisição de agendamento de consulta ou exame
- {{idPostagemConteudo}}: identificador do conteúdo da postagem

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
            "codPostagemConteudoPostagem": 1928,
            "links": [
                {
                    "rel": "detalhe",
                    "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/2087/conteudos/1928"
                }
            ]
        },
        {
            "codPostagemConteudoPostagem": 1934,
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
  "codPostagemConteudoPost": 1928,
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

- Endpoint: POST {{urlMetamodelo}}/tipos-postagem
- Request headers:
  - appToken: {{appToken}}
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
  - Location: {{urlMetamodelo}}/tipos-postagem/{{idTipoPostagem}}
- Response body:
  - Nenhum

### Consulta de tipo de postagem de atendimento em estabelecimento de saúde

- Endpoint: GET {{urlMetamodelo}}/tipos-postagem/221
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

- Endpoint: POST {{urlMetamodelo}}/postagens/conteudos
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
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
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemAtendimento}}/conteudos/{{codPostagemConteudo}}
- Response body:
  - Nenhum

## Criação do conteúdo da postagem de checkin

- Endpoint: POST {{urlMetamodelo}}/postagens/{{codPostagemAtendimento}}/conteudos
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "JSON": "{ \"descricao\": \"check-in\", \"checkInMetodo\": \"georef|gps|manual\", \"timestamp\": \"{{currentTime}}\", \"latitude\": -30.036588, \"longitude\": -51.209567 }"
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemAtendimento}}/conteudos/{{codPostagemConteudo}}
- Response body:
  - Nenhum

## Criação do conteúdo da postagem de etapa

- Endpoint: POST {{urlMetamodelo}}/postagens/{{codPostagemAtendimento}}/conteudos
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "JSON": "{ \"descricao\": \"teste\", \"timestamp\": \"{{currentTime}}\" }"
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemAtendimento}}/conteudos/{{codPostagemConteudo}}
- Response body:
  - Nenhum

## Criação do conteúdo da postagem de checkout

- Endpoint: POST {{urlMetamodelo}}/postagens/{{codPostagemAtendimento}}/conteudos
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "JSON": "{ \"descricao\": \"check-out\", \"checkOutMetodo\": \"georef|gps|manual\", \"timestamp\": \"{{currentTime}}\", \"latitude\": -30.036588, \"longitude\": -51.209567 }"
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemAtendimento}}/conteudos/{{codPostagemConteudo}}
- Response body:
  - Nenhum

# REGISTRO DE FEEDBACKS SOBRE ESTABELECIMENTOS DE SAÚDE

## Pré-Requisitos

### Cadastro do tipo de postagem de feedback positivo

- Endpoint: POST {{urlMetamodelo}}/tipos-postagem
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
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
  - Location: {{urlMetamodelo}}/tipos-postagem/{{idTipoPostagem}}
- Response body:
  - Nenhum

### Consulta de tipo de postagem de feedback positivo

- Endpoint: GET {{urlMetamodelo}}/tipos-postagem/222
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

- Endpoint: POST {{urlMetamodelo}}/tipos-postagem
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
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
  - Location: {{urlMetamodelo}}/tipos-postagem/{{idTipoPostagem}}
- Response body:
  - Nenhum

### Consulta de tipo de postagem de feedback negativo

- Endpoint: GET {{urlMetamodelo}}/tipos-postagem/223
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

## Criação da postagem de feedback positivo (elogio)

- Esta postagem deve estar relacionada à postagem de atendimento.
- Avaliar a possibilidade de relacionar esse tipo de postagem a um grupo de usuários (gestor do estabelecimento de saúde), com envio de notificação.

- Endpoint: POST {{urlMetamodelo}}/postagens/conteudos
- Request headers
  - appToken: {{appToken}} 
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
      "codPostagem": {{codPostagemAtendimento}}
    },
    "tipo": {
      "codTipoPostagem": 222
    }
  }
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemFeedback}}
- Response body:
  - Nenhum

## Criação da postagem de feedback negativo (reclamação)

- Esta postagem deve estar relacionada à postagem de atendimento.
- Avaliar a possibilidade de relacionar esse tipo de postagem a um grupo de usuários (gestor do estabelecimento de saúde), com envio de notificação.

- Endpoint: POST {{urlMetamodelo}}/postagens/conteudos
- Request headers: 
  - appToken: {{appToken}}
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
      "codPostagem": {{codPostagemAtendimento}}
    },
    "tipo": {
      "codTipoPostagem": 223
    }
  }
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemFeedback}}
- Response body:
  - Nenhum

## Consulta da postagem de feedback

- Endpoint: GET {{urlMetamodelo}}/postagens/{{codPostagemFeedback}}
- Request headers:
  - appToken: {{appToken}}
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
            "codPostagemConteudoPostagem": 1569,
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

## Consulta dos conteúdos da postagem de feedback

Endpoint: GET {{urlMetamodelo}}/postagens/{{codPostagemFeedback}}/conteudos
- Request headers:
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
    "codPostagemConteudoPost": 1569,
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

### Cadastrar imagem em conteúdo postagem (máximo 4MB)

- Endpoint: POST {{url-metamodelo}}/postagens/{{codPostagemFeedback}}/conteudos/{{codPostagemFeedbackConteudo}}/conteudoBinario
- Request headers:
  - appToken: {{appToken}}
  - appIdentifier: {{appIdentifier}}
	- formData: "image/jpeg"
- Request body: file
- Response headers:
  - {{url-metamodelo}}/postagens/{{codPostagemFeedback}}/conteudos/{{codPostagemFeedbackConteudo}}
- Response body:

## Consulta da imagem da postagem de feedback

Endpoint: GET {{url-metamodelo}}/postagens/{{codPostagemFeedback}}/conteudos/{{codPostagemFeedbackConteudo}}/conteudoBinario
- Request headers:
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response headers:
  - ContentType: "image/jpeg"
- Response body: file

# QUESTIONÁRIOS DE AVALIAÇÃO DE ATENDIMENTOS

## Pré-requisitos

### Cadastro do tipo de postagem de questionário de avaliação

- Endpoint: POST {{urlMetamodelo}}/tipos-postagem
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "codAplicativo": {{appIdentifier}},
  "codTipoObjetoDestino": 100,
  "descricao": "questionário de avaliação de atendimento",
  "textoFormatoJson": "Armazena os diferentes modelos de questionários de avaliação de atendimentoque serão respondidos pelas pessoas. Formato do JSON: {...}"
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/tipos-postagem/{{idTipoPostagem}}
- Response body:
  - Nenhum

### Consulta de tipo de postagem de questionário de avaliação

- Endpoint: GET {{urlMetamodelo}}/tipos-postagem/229
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response body:
```json
{
  "cod": 229,
  "descricao": "questionário de avaliação de atendimento",
  "textoFormatoJson": "Armazena os diferentes modelos de questionários de avaliação de atendimentoque serão respondidos pelas pessoas. Formato do JSON: {...}",
  "dataHoraCriacao": "2016-10-18T14:52:06BRST",
	"codTipoObjetoDestino": 100,
	"links": [
		{
			"rel": "self",
			"href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/229"
		},
		{
			"rel": "aplicativo",
			"href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/{{appIdentifier}}"
		}
  ]
}
```

### Cadastro do tipo de postagem de resposta a questionário de avaliação

- Endpoint: POST {{urlMetamodelo}}/tipos-postagem
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "codAplicativo": {{appIdentifier}},
  "codTipoObjetoDestino": 100,
  "descricao": "questionário de avaliação preenchido",
  "textoFormatoJson": "Armazena as respostas dadas por um usuário após dar check-out em um estabelecimento. Formato do JSON: { \"codQuestao\": codQuestao, \"opcoes\": [codOpcao] }"
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/tipos-postagem/{{idTipoPostagem}}
- Response body:
  - Nenhum

### Consulta de tipo de postagem de resposta a questionário de avaliação

- Endpoint: GET {{urlMetamodelo}}/tipos-postagem/233
- Request headers:
  - Nenhum
- Request body:
  - Nenhum
- Response body:
```json
{
  "cod": 233,
	"descricao": "questionário de avaliação preenchido",
	"textoFormatoJson": "Armazena as respostas dadas por um usuário após dar check-out em um estabelecimento. Formato do JSON: { \"codQuestao\": codQuestao, \"opcoes\": [codOpcao] }",
	"dataHoraCriacao": "2016-10-19T18:56:56BRST",
	"codTipoObjetoDestino": 100,
	"links": [
		{
			"rel": "self",
			"href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/233"
		},
		{
			"rel": "aplicativo",
			"href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/{{appIdentifier}}"
		}
  ]
}
```

## Exemplo de questionário:
```json
{
	"perguntas": 
	[
		{
			"idPergunta": 1,
			"enunciado": "De 1 a 5, sendo 1 muito ruim e 5 muito bom, qual sua opinião sobre o estabelecimento?",
			"tipo": "valor",
			"minimo": 1,
			"maximo": 5,
			"proximasPerguntas": 
			[
				{
					"idCondicao": 1,
					"condicao": "resposta<3",
					"idProximaPergunta": 2
				},
				{
					"idCondicao": 2,
					"condicao": "resposta>3",
					"idProximaPergunta": 3
				},
				{
					"idCondicao": 3,
					"condicao": "resposta=3",
					"idProximaPergunta": 4
				}
			]
		},
		{
			"idPergunta": 2,
			"enunciado": "Explique o que mais lhe desagradou:",
			"tipo": "texto",
			"maxTexto": 300,
			"proximasPerguntas": [
				{
					"idCondicao": 1,
					"condicao": true,
					"idProximaPergunta": 4
				}
			]
		},
		{
			"idPergunta": 3,
			"enunciado": "Indique as 2 coisas que mais lhe agradaram no estabelecimento:",
			"tipo": "multi",
			"maxOpcoes": 3,
			"opcoes": 
			[
				{
					"idOpcao": 1,
					"rotulo": "1",
					"descricao": "Tempo de atendimento"
				},
				{
					"idOpcao": 2,
					"rotulo": "2",
					"descricao": "Equipe médica"
				},
				{
					"idOpcao": 3,
					"rotulo": "3",
					"descricao": "Equipe de enfermagem"
				},
				{
					"idOpcao": 4,
					"rotulo": "4",
					"descricao": "Realização de exames"
				},
				{
					"idOpcao": 5,
					"rotulo": "5",
					"descricao": "Equipamentos"
				},
				{
					"idOpcao": 6,
					"rotulo": "6",
					"descricao": "Localização"
				},
				{
					"idOpcao": 7,
					"rotulo": "7",
					"descricao": "Limpeza"
				}
			],
			"proximasPerguntas": 
			[
				{
					"idCondicao": 1,
					"condicao": "resposta=2",
					"idProximaPergunta": 4
				},
				{
					"idCondicao": 2,
					"condicao": true,
					"idProximaPergunta": 7
				}
			]
		},
		{
			"idPergunta": 4,
			"enunciado": "Qual a especialidade do médico que lhe atendeu?",
			"tipo": "simples",
			"opcoes": 
			[
				{
					"idOpcao": 1,
					"rotulo": "1",
					"descricao": "Não fui atendido por um médico"
				},
				{
					"idOpcao": 2,
					"rotulo": "2",
					"descricao": "Médico do trabalho"
				},
				{
					"idOpcao": 3,
					"rotulo": "3",
					"descricao": "Médico infectologista"
				},
				{
					"idOpcao": 4,
					"rotulo": "4",
					"descricao": "Cirurgião dentista - traumatologista bucomaxilofacial"
				},
				{
					"idOpcao": 5,
					"rotulo": "5",
					"descricao": "Médico cardiologista"
				},
				{
					"idOpcao": 6,
					"rotulo": "6",
					"descricao": "Médico clínico"
				},
				{
					"idOpcao": 7,
					"rotulo": "7",
					"descricao": "Médico fisiatra"
				},
				{
					"idOpcao": 8,
					"rotulo": "8",
					"descricao": "Médico neurocirurgião"
				},
				{
					"idOpcao": 9,
					"rotulo": "9",
					"descricao": "Médico endoscopista" 
				},
				{
					"idOpcao": 10,
					"rotulo": "10",
					"descricao": "Outro" 
				}
			],
			"proximasPerguntas":
			[
				{
					"idCondicao": 1,
					"condicao": "resposta=1",
					"idProximaPergunta": 5
				},
				{
					"idCondicao": 2,
					"condicao": "resposta=10",
					"idProximaPergunta": 6
				},
				{
					"idCondicao": 3,
					"condicao": true,
					"idProximaPergunta": 7
				}
			]
		},
		{
			"idPergunta": 5,
			"enunciado": "Explique por que você não foi atendido por um médico:",
			"tipo": "texto",
			"maxTexto": 300,
			"proximasPerguntas": [
				{
					"idCondicao": 1,
					"condicao": true,
					"idProximaPergunta": 7
				}
			]
		},
		{
			"idPergunta": 6,
			"enunciado": "Qual?",
			"tipo": "texto",
			"maxTexto": 300,
			"proximasPerguntas": [
				{
					"idCondicao": 1,
					"condicao": true,
					"idProximaPergunta": 7
				}
			]
		},
		{
			"idPergunta": 7,
			"enunciado": "Dê sua opinião geral sobre o atendimento",
			"tipo": "texto",
			"maxTexto": 300
		}
	]
}
```

Lógica dos questionários:
- tipo de pergunta:
	- simples = escolha simples
	- multi = escolha múltipla
	- texto = texto livre
	- valor = escala de valores
- As condições são avaliadas na sequência, logo, a última sendo true funciona como "else" ou "default"

## Cadastro de questionário de avaliação de atendimento em estabelecimento de saúde

- Endpoint: POST {{urlMetamodelo}}/postagens/conteudos
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "conteudo": {
    "JSON": "{ \"perguntas\":  [ { \"idPergunta\": 1, \"enunciado\": \"De 1 a 5, sendo 1 muito ruim e 5 muito bom, qual sua opinião sobre o estabelecimento?\", \"tipo\": \"valor\", \"minimo\": 1, \"maximo\": 5, \"proximasPerguntas\":  [ { \"idCondicao\": 1, \"condicao\": \"resposta<3\", \"idProximaPergunta\": 2 }, { \"idCondicao\": 2, \"condicao\": \"resposta>3\", \"idProximaPergunta\": 3 }, { \"idCondicao\": 3, \"condicao\": \"resposta=3\", \"idProximaPergunta\": 4 } ] }, { \"idPergunta\": 2, \"enunciado\": \"Explique o que mais lhe desagradou:\", \"tipo\": \"texto\", \"maxTexto\": 300, \"proximasPerguntas\": [ { \"idCondicao\": 1, \"condicao\": true, \"idProximaPergunta\": 4 } ] }, { \"idPergunta\": 3, \"enunciado\": \"Indique as 2 coisas que mais lhe agradaram no estabelecimento:\", \"tipo\": \"multi\", \"maxOpcoes\": 3, \"opcoes\":  [ { \"idOpcao\": 1, \"rotulo\": \"1\", \"descricao\": \"Tempo de atendimento\" }, { \"idOpcao\": 2, \"rotulo\": \"2\", \"descricao\": \"Equipe médica\" }, { \"idOpcao\": 3, \"rotulo\": \"3\", \"descricao\": \"Equipe de enfermagem\" }, { \"idOpcao\": 4, \"rotulo\": \"4\", \"descricao\": \"Realização de exames\" }, { \"idOpcao\": 5, \"rotulo\": \"5\", \"descricao\": \"Equipamentos\" }, { \"idOpcao\": 6, \"rotulo\": \"6\", \"descricao\": \"Localização\" }, { \"idOpcao\": 7, \"rotulo\": \"7\", \"descricao\": \"Limpeza\" } ], \"proximasPerguntas\":  [ { \"idCondicao\": 1, \"condicao\": \"resposta=2\", \"idProximaPergunta\": 4 }, { \"idCondicao\": 2, \"condicao\": true, \"idProximaPergunta\": 7 } ] }, { \"idPergunta\": 4, \"enunciado\": \"Qual a especialidade do médico que lhe atendeu?\", \"tipo\": \"simples\", \"opcoes\":  [ { \"idOpcao\": 1, \"rotulo\": \"1\", \"descricao\": \"Não fui atendido por um médico\" }, { \"idOpcao\": 2, \"rotulo\": \"2\", \"descricao\": \"Médico do trabalho\" }, { \"idOpcao\": 3, \"rotulo\": \"3\", \"descricao\": \"Médico infectologista\" }, { \"idOpcao\": 4, \"rotulo\": \"4\", \"descricao\": \"Cirurgião dentista - traumatologista bucomaxilofacial\" }, { \"idOpcao\": 5, \"rotulo\": \"5\", \"descricao\": \"Médico cardiologista\" }, { \"idOpcao\": 6, \"rotulo\": \"6\", \"descricao\": \"Médico clínico\" }, { \"idOpcao\": 7, \"rotulo\": \"7\", \"descricao\": \"Médico fisiatra\" }, { \"idOpcao\": 8, \"rotulo\": \"8\", \"descricao\": \"Médico neurocirurgião\" }, { \"idOpcao\": 9, \"rotulo\": \"9\", \"descricao\": \"Médico endoscopista\"  }, { \"idOpcao\": 10, \"rotulo\": \"10\", \"descricao\": \"Outro\"  } ], \"proximasPerguntas\": [ { \"idCondicao\": 1, \"condicao\": \"resposta=1\", \"idProximaPergunta\": 5 }, { \"idCondicao\": 2, \"condicao\": \"resposta=10\", \"idProximaPergunta\": 6 }, { \"idCondicao\": 3, \"condicao\": true, \"idProximaPergunta\": 7 } ] }, { \"idPergunta\": 5, \"enunciado\": \"Explique por que você não foi atendido por um médico:\", \"tipo\": \"texto\", \"maxTexto\": 300, \"proximasPerguntas\": [ { \"idCondicao\": 1, \"condicao\": true, \"idProximaPergunta\": 7 } ] }, { \"idPergunta\": 6, \"enunciado\": \"Qual?\", \"tipo\": \"texto\", \"maxTexto\": 300, \"proximasPerguntas\": [ { \"idCondicao\": 1, \"condicao\": true, \"idProximaPergunta\": 7 } ] }, { \"idPergunta\": 7, \"enunciado\": \"Dê sua opinião geral sobre o atendimento\", \"tipo\": \"texto\", \"maxTexto\": 300 } ] }"
  },
  "postagem": {
    "autor": {
      "codPessoa": {{currentUser}}
    },
    "tipo": {
      "codTipoPostagem": 229
    }
  }
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemQuestionario}}
- Response body:
  - Nenhum

## Consulta de questionário

- Endpoint: GET {{urlMetamodelo}}/postagens/{{codPostagemQuestionario}}
- Request headers: 
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
  "codPostagem": 4456,
  "dataHoraPostagem": "2016-11-12T17:00:12BRST",
  "codAutor": 1744,
  "conteudos": [
    {
      "codConteudoPostagem": 3628,
      "links": [
        {
          "rel": "detalhe",
          "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4456/conteudos/3628"
        }
      ]
    }
  ],
  "codTipoPostagem": 229,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4456"
    }
  ]
}
```

## Consulta de perguntas de questionário

- Endpoint: GET {{url-metamodelo}}/postagens/{{codPostagemQuestionario}}/conteudos/{{codPostagemQuestionarioConteudo}}
- Request headers: 
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response headers:
  - Nenhum
- Response body:
```json
{
  "codConteudoPost": 3628,
  "postagem": {
    "codPostagem": 4456,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4456"
      }
    ]
  },
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4456/conteudos/3628"
    }
  ],
  "JSON": "{ \"perguntas\":  [ { \"idPergunta\": 1, \"enunciado\": \"De 1 a 5, sendo 1 muito ruim e 5 muito bom, qual sua opinião sobre o estabelecimento?\", \"tipo\": \"valor\", \"minimo\": 1, \"maximo\": 5, \"proximasPerguntas\":  [ { \"idCondicao\": 1, \"condicao\": \"resposta<3\", \"idProximaPergunta\": 2 }, { \"idCondicao\": 2, \"condicao\": \"resposta>3\", \"idProximaPergunta\": 3 }, { \"idCondicao\": 3, \"condicao\": \"resposta=3\", \"idProximaPergunta\": 4 } ] }, { \"idPergunta\": 2, \"enunciado\": \"Explique o que mais lhe desagradou:\", \"tipo\": \"texto\", \"maxTexto\": 300, \"proximasPerguntas\": [ { \"idCondicao\": 1, \"condicao\": true, \"idProximaPergunta\": 4 } ] }, { \"idPergunta\": 3, \"enunciado\": \"Indique as 2 coisas que mais lhe agradaram no estabelecimento:\", \"tipo\": \"multi\", \"maxOpcoes\": 3, \"opcoes\":  [ { \"idOpcao\": 1, \"rotulo\": \"1\", \"descricao\": \"Tempo de atendimento\" }, { \"idOpcao\": 2, \"rotulo\": \"2\", \"descricao\": \"Equipe médica\" }, { \"idOpcao\": 3, \"rotulo\": \"3\", \"descricao\": \"Equipe de enfermagem\" }, { \"idOpcao\": 4, \"rotulo\": \"4\", \"descricao\": \"Realização de exames\" }, { \"idOpcao\": 5, \"rotulo\": \"5\", \"descricao\": \"Equipamentos\" }, { \"idOpcao\": 6, \"rotulo\": \"6\", \"descricao\": \"Localização\" }, { \"idOpcao\": 7, \"rotulo\": \"7\", \"descricao\": \"Limpeza\" } ], \"proximasPerguntas\":  [ { \"idCondicao\": 1, \"condicao\": \"resposta=2\", \"idProximaPergunta\": 4 }, { \"idCondicao\": 2, \"condicao\": true, \"idProximaPergunta\": 7 } ] }, { \"idPergunta\": 4, \"enunciado\": \"Qual a especialidade do médico que lhe atendeu?\", \"tipo\": \"simples\", \"opcoes\":  [ { \"idOpcao\": 1, \"rotulo\": \"1\", \"descricao\": \"Não fui atendido por um médico\" }, { \"idOpcao\": 2, \"rotulo\": \"2\", \"descricao\": \"Médico do trabalho\" }, { \"idOpcao\": 3, \"rotulo\": \"3\", \"descricao\": \"Médico infectologista\" }, { \"idOpcao\": 4, \"rotulo\": \"4\", \"descricao\": \"Cirurgião dentista - traumatologista bucomaxilofacial\" }, { \"idOpcao\": 5, \"rotulo\": \"5\", \"descricao\": \"Médico cardiologista\" }, { \"idOpcao\": 6, \"rotulo\": \"6\", \"descricao\": \"Médico clínico\" }, { \"idOpcao\": 7, \"rotulo\": \"7\", \"descricao\": \"Médico fisiatra\" }, { \"idOpcao\": 8, \"rotulo\": \"8\", \"descricao\": \"Médico neurocirurgião\" }, { \"idOpcao\": 9, \"rotulo\": \"9\", \"descricao\": \"Médico endoscopista\"  }, { \"idOpcao\": 10, \"rotulo\": \"10\", \"descricao\": \"Outro\"  } ], \"proximasPerguntas\": [ { \"idCondicao\": 1, \"condicao\": \"resposta=1\", \"idProximaPergunta\": 5 }, { \"idCondicao\": 2, \"condicao\": \"resposta=10\", \"idProximaPergunta\": 6 }, { \"idCondicao\": 3, \"condicao\": true, \"idProximaPergunta\": 7 } ] }, { \"idPergunta\": 5, \"enunciado\": \"Explique por que você não foi atendido por um médico:\", \"tipo\": \"texto\", \"maxTexto\": 300, \"proximasPerguntas\": [ { \"idCondicao\": 1, \"condicao\": true, \"idProximaPergunta\": 7 } ] }, { \"idPergunta\": 6, \"enunciado\": \"Qual?\", \"tipo\": \"texto\", \"maxTexto\": 300, \"proximasPerguntas\": [ { \"idCondicao\": 1, \"condicao\": true, \"idProximaPergunta\": 7 } ] }, { \"idPergunta\": 7, \"enunciado\": \"Dê sua opinião geral sobre o atendimento\", \"tipo\": \"texto\", \"maxTexto\": 300 } ] }"
}
```

## Criação de um questionário preenchido

- Endpoint: POST {{urlMetamodelo}}/postagens/conteudos
- Request headers: 
  - appToken: {{appToken}}
  - appIdentifier: {{appIdentifier}}
- Request body:
```json
{
  "conteudo": {
    "JSON": "{ \"idQuestionario\": 4456 }"
  },
  "postagem": {
    "autor": {
      "codPessoa": {{currentUser}}
    },
    "postagemRelacionada": {
      "codPostagem": {{codPostagemAtendimento}}
    },
    "tipo": {
      "codTipoPostagem": 233
    }
  }
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemQuestionarioPreenchido}}
- Response body:
  - Nenhum

- O primeiro conteúdo da postagem de um questionário preenchido sempre será o identificador do questionário correspondente

## Criação de uma resposta a uma pergunta de um questionário preenchido

- Endpoint: POST {{urlMetamodelo}}/postagens/{{codPostagemQuestionarioPreenchido}}/conteudos
- Request headers: 
  - appToken: {{appToken}}
  - appIdentifier: {{appIdentifier}}
- Request bodies para 5 perguntas:
```json
{
  "JSON": "{ \"codQuestao\": 1 }",
  "valor": 2
}
```
```json
{
  "JSON": "{ \"codQuestao\": 2 }",
  "texto": "O que mais me desagradou foi a localização"
}
```
```json
{
  "JSON": "{ \"codQuestao\": 3, \"opcoes\": [ 2, 5 ] }"
}
```
```json
{
  "JSON": "{ \"codQuestao\": 4 }",
  "valor": 2
}
```
```json
{
  "JSON": "{ \"codQuestao\": 7 }",
  "texto": "Excelente posto de saúde!"
}
```
- Response headers:
  - Location: {{urlMetamodelo}}/postagens/{{codPostagemQuestionarioPreenchido}}/conteudos/{{codPostagemQuestionarioPreenchidoResposta}}
- Response body:
  - Nenhum

## Recuperar um questionário preenchido

- Endpoint: GET {{url-metamodelo}}/postagens/{{codQuestionarioPreenchido}}
- Request headers:
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response:
```json
{
  "codPostagem": 4459,
  "dataHoraPostagem": "2016-11-12T17:15:35BRST",
  "codAutor": 1744,
  "conteudos": [
    {
      "codConteudoPostagem": 3631,
      "links": [
        {
          "rel": "detalhe",
          "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3631"
        }
      ]
    },
    {
      "codConteudoPostagem": 3632,
      "links": [
        {
          "rel": "detalhe",
          "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3632"
        }
      ]
    },
    {
      "codConteudoPostagem": 3633,
      "links": [
        {
          "rel": "detalhe",
          "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3633"
        }
      ]
    },
    {
      "codConteudoPostagem": 3634,
      "links": [
        {
          "rel": "detalhe",
          "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3634"
        }
      ]
    },
    {
      "codConteudoPostagem": 3635,
      "links": [
        {
          "rel": "detalhe",
          "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3635"
        }
      ]
    },
    {
      "codConteudoPostagem": 3636,
      "links": [
        {
          "rel": "detalhe",
          "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3636"
        }
      ]
    }
  ],
  "codTipoPostagem": 233,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459"
    }
  ]
}
```

## Recuperar as respostas de um questionário preenchido

- Endpoint: GET {{url-metamodelo}}/postagens/{{codQuestionarioPreenchido}}
- Request headers:
  - appToken: {{appToken}}
- Request body:
  - Nenhum
- Response:
```json
{
  "codConteudoPost": 3631,
  "postagem": {
    "codPostagem": 4459,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459"
      }
    ]
  },
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3631"
    }
  ],
  "JSON": "{ \"idQuestionario\": 4456 }"
}
```
```json
{
  "codConteudoPost": 3632,
  "postagem": {
    "codPostagem": 4459,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459"
      }
    ]
  },
  "valor": 2,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3632"
    }
  ],
  "JSON": "{ \"codQuestao\": 1 }"
}
```
```json
{
  "codConteudoPost": 3633,
  "texto": "O que mais me desagradou foi a localização",
  "postagem": {
    "codPostagem": 4459,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459"
      }
    ]
  },
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3633"
    }
  ],
  "JSON": "{ \"codQuestao\": 2 }"
}
```
```json
{
  "codConteudoPost": 3634,
  "postagem": {
    "codPostagem": 4459,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459"
      }
    ]
  },
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3634"
    }
  ],
  "JSON": "{ \"codQuestao\": 3, \"opcoes\": [ 2, 5 ] }"
}
```
```json
{
  "codConteudoPost": 3635,
  "postagem": {
    "codPostagem": 4459,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459"
      }
    ]
  },
  "valor": 2,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3635"
    }
  ],
  "JSON": "{ \"codQuestao\": 4 }"
}
```
```json
{
  "codConteudoPost": 3636,
  "texto": "Excelente posto de saúde!",
  "postagem": {
    "codPostagem": 4459,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459"
      }
    ]
  },
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/4459/conteudos/3636"
    }
  ],
  "JSON": "{ \"codQuestao\": 7 }"
}
```

# Agendamento de consultas

## Pré-requisitos

### Cadastro do tipo de postagem de solicitação de agendamento de consulta

- Endpoint: POST {{urlMetamodelo}}/tipos-postagem
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "codAplicativo": {{appIdentifier}},
  "codTipoObjetoDestino": 100,
  "descricao": "requisição de agendamento de consulta ou exame",
  "textoFormatoJson": "Armazena as requisições de agendamento de consulta ou exame em um estabelecimento registradas pelas pessoas. Formato do JSON: {...}"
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
  "cod": 230,
  "descricao": "requisição de agendamento de consulta ou exame",
  "textoFormatoJson": "Armazena as requisições de agendamento de consulta ou exame em um estabelecimento registradas pelas pessoas. Formato do JSON: {...}",
  "dataHoraCriacao": "2016-10-18T17:03:15BRST",
  "codTipoObjetoDestino": 100,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/230"
    },
    {
      "rel": "aplicativo",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/348"
    }
  ]
}
```

## Criar solicitação de agendamento (vincula um cliente com um estabelecimento)

- Na tela de detalhes de estabelecimento, incluir mais um botão além do "Iniciar Atendimento": "Agendar consulta ou exame"
- O usuário deverá obrigatoriamente informar:
  - nome
  - telefone
  - email
  - endereco
- Permitir que o usuário selecione entre 2 opções: consulta ou exame
- Se for consulta:
	- Listar e permitir selecionar uma das especialidades dos profissionais que atuam no estabelecimento: GET {{url-mapadasaude}}/profissionais/unidade/{{codUnidade}} (cod do estabelecimento)
- Se for exame:
	- Listar e permitir selecionar um dos serviços prestados no estabelecimento: GET {{url-mapadasaude}}/servicos/unidade/{{codUnidade}} (cod do estabelecimento)
- A opção selecionada irá em "especialidadeAtendimento"
- Avaliar a possibilidade de relacionar esse tipo de postagem a um grupo de usuários (gestor do estabelecimento de saúde), com envio de notificação.

Exemplo de solicitação:
```json
{
	"tipoAtendimento": "consulta|exame",
	"especialidadeAtendimento": "Nutricionista",
	"pessoa": {
		"nome": "???",
		"telefone": "???",
		"email": "???",
		"endereco": "???"
	}
}
```

- Endpoint: POST /postagens
- Request headers:
  - appIdentifier: {{appIdentifier}}
  - appToken: {{appToken}}
- Request body:
```json
{
  "conteudo": {
    "JSON": "{ \"tipoAtendimento\": \"consulta|exame\", \"especialidadeAtendimento\": \"Nutricionista\", \"pessoa\": {  \"nome\": \"???\",  \"telefone\": \"???\",  \"email\": \"???\",  \"endereco\": \"???\" } }"
  },
  "postagem": {
    "autor": {
      "codPessoa": {{currentUser}}
    },
		"codTipoObjetoDestino": 100,
		"codObjetoDestino": {{codUnidade}},
		"latitude": -30.036588,
		"longitude": -51.209567,
    "tipo": {
      "codTipoPostagem": 230
    }
  }
}
```
- Response headers:
  - Location: URI do objeto criado
- Response body:
  - Nenhum
