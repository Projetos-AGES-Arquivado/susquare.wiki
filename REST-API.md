Ver referência no [repositório do Git da REST API do TCU](https://github.com/AppCivicoPlataforma/AppCivico/blob/master/EstabelecimentosAPI.md#especialidades-habilitadas-disponíveis).

Os endpoints da REST API do TCU serão redirecionados para endpoints da REST API SUSquare.
- Base URI SUSquare: http://10.32.223.6/susquare/api
- Base URI TCU: http://mobile-aceite.tcu.gov.br:80/mapa-da-saude/rest

# AUTENTICAÇÃO

A aplicação utilizará autenticação baseada em OAUTH2, com grant type via "resource owner credentials":

Para testes, utilizaremos os seguintes valores:
- appkey: susquare
- appsecret: c3af7110cee2046c9330a7897cec2666
- scope: não será utilizado

- Endpoint: POST /oauth
- Headers:
  - Authorization: Basic ZG9jLnNwYWNlLnNpZ25lcjo0MDdhNGQ4MGZjZTc5MTc1MWNkODNhYjFhZjNkOWIyNg== // MD5 aplicado em appkey:appsecret
- Request:
```json
{
    "grant_type":"password",
    "username":"???", // identificador gerado no momento do registro do usuário no aplicativo - armazenado no app
    "password":"???" // token recebido no momento do registro - armazenado no app
}
```
- Response:
```json
{
    "token_type":"Bearer",
	"expires_in":"???", // um timestamp
	"access_token":"???", // token de acesso - deve ser enviado em todo e qualquer request
	"refresh_token":"???" // token de renovação
}
```

Em cada request:

- Headers:
  - Authorization: Bearer <access_token>

# ESTABELECIMENTOS

## Consulta geral de estabelecimentos

### TCU

- Endpoint: GET /estabelecimentos
- Query parameters:
  - especialidade=<nome_especialidade>
  - municipio=<nome_municipio>&uf=<uf>
  - campos=<lista de campos a retornar>
  - pagina=<pagina>
  - quantidade=<quantidade>
- Response:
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
	},
	{
		//...
	}
]
```

### SUSquare

- Endpoint: GET /estabelecimentos
- Query parameters:
  - especialidade=<nome_especialidade>
  - municipio=<nome_municipio>&uf=<uf>
  - campos=<lista de campos a retornar>
  - pagina=<pagina>
  - quantidade=<quantidade>
- Response:
```json
[
	{
		// ???
	},
	{
		//...
	}
]
```

## Consulta de estabelecimentos por coordenadas

### TCU

- Endpoint: GET /estabelecimentos/latitude/{latitude}/longitude/{longitude}/raio/{raio}
- Query parameters:
  - texto=<text> // Campo a ser utilizado para busca textual livre em cima dos dados contidos na descrição completa do estabelecimento, como por exemplo: especialidades, serviços e profissionais.
  - categoria=<categoria> // Campo utilizado para filtrar os estabelecimentos de saúde por categorias específicas. São elas: hospital, posto de saúde, urgência, samu, farmácia, clínica, consultório, laboratório, apoio à saúde, atenção específica, unidade administrativa, atendimento domiciliar. Apenas uma categoria pode ser pesquisada por vez.
  - campos=<lista de campos a retornar>
  - pagina=<pagina>
  - quantidade=<quantidade>
- Response:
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
	},
	{
		//...
	}
]
```

### SUSquare

- Endpoint SUSquare: GET /estabelecimentos
- Query parameters:
  - latitude=<latitude>
  - longitude=<longitude>
  - raio=<raio>
  - texto=<text> // Campo a ser utilizado para busca textual livre em cima dos dados contidos na descrição completa do estabelecimento, como por exemplo: especialidades, serviços e profissionais.
  - categoria=<categoria> // Campo utilizado para filtrar os estabelecimentos de saúde por categorias específicas. São elas: hospital, posto de saúde, urgência, samu, farmácia, clínica, consultório, laboratório, apoio à saúde, atenção específica, unidade administrativa, atendimento domiciliar. Apenas uma categoria pode ser pesquisada por vez.
  - campos=<lista de campos a retornar>
  - pagina=<pagina>
  - quantidade=<quantidade>
- Response:
```json
[
	{
		// ???
	},
	{
		//...
	}
]
```

### Consulta de estabelecimentos por código

#### TCU

- Endpoint: GET /estabelecimentos/{codUnidade}
- Query parameters: não
- Response:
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

### SUSQuare

- Endpoint: GET /estabelecimentos/{codUnidade}
- Query parameters: não
- Response:
```json
{
	// ???
}
```

## Consulta de profissionais do estabelecimento

### TCU

- Endpoint: GET /profissionais/unidade/{codUnidade}
- Query parameters: não
- Response:
```json
[
	{
		"descricaoAtividadeProfissional": "MEDICO ANESTESIOLOGISTA ",
		"quantidadeProfissionais": 24
	},
	{
		"descricaoAtividadeProfissional": "MEDICO CARDIOLOGISTA ",
		"quantidadeProfissionais": 13
	},
	{
		//...
	}
]
```

### SUSQuare

- Endpoint: GET /estabelecimentos/{codUnidade}/profissionais
- Query parameters: não
- Response:
```json
[
	{
		"descricaoAtividadeProfissional": "MEDICO ANESTESIOLOGISTA ",
		"quantidadeProfissionais": 24
	},
	{
		"descricaoAtividadeProfissional": "MEDICO CARDIOLOGISTA ",
		"quantidadeProfissionais": 13
	},
	{
		//...
	}
]
```

## Consulta de especialidades do estabelecimento

### TCU

- Endpoint: GET /especialidades/unidade/{codUnidade}
- Query parameters: não
- Response:
```json
[
	{
		"descricaoHabilitacao": "QUEIMADOS",
		"descricaoGrupo": "CENTRO DE REFERENCIA EM ASSISTENCIA A QUEIMADOS - MEDIA COMPLEXIDADE"
	},
	{
		"descricaoHabilitacao": "QUEIMADOS",
		"descricaoGrupo": "CENTRO DE REFERENCIA EM ASSISTENCIA A QUEIMADOS - ALTA COMPLEXIDADE"
	},
	{
		//...
	}
]
```

### SUSQuare

- Endpoint: GET /estabelecimentos/{codUnidade}/especialidades
- Query parameters: não
- Response:
```json
[
	{
		"descricaoHabilitacao": "QUEIMADOS",
		"descricaoGrupo": "CENTRO DE REFERENCIA EM ASSISTENCIA A QUEIMADOS - MEDIA COMPLEXIDADE"
	},
	{
		"descricaoHabilitacao": "QUEIMADOS",
		"descricaoGrupo": "CENTRO DE REFERENCIA EM ASSISTENCIA A QUEIMADOS - ALTA COMPLEXIDADE"
	},
	{
		//...
	}
]
```

## Consulta de serviços especializados oferecidos pelo estabelecimento

### TCU

- Endpoint: GET /servicos/unidade/{codUnidade}
- Query parameters: não
- Response:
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
	},
	{
		//...
	}
 ]
```

### SUSQuare

- Endpoint: GET /estabelecimentos/{codUnidade}/servicos
- Query parameters: não
- Response:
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
	},
	{
		//...
	}
 ]
```

## Consulta de especialidades existentes (para consulta de estabelecimentos por especialidade)

### TCU

Não disponível

### SUSquare

- Endpoint: GET /estabelecimentos/especialidades 

Criar documentos no MongoDB:
- DST/AIDS
- NEFROLOGIA
- OSTEOGENESIS IMPERFECTA
- TRANSEXUALIZADOR
- NEUROLOGIA/NEUROCIRURGIA
- PNEUMOLOGIA
- TRANSPLANTES
- ATENCAO A SAUDE AUDITIVA
- UNIDADE TERAPIA INTENSIVA
- TRAUMATO-ORTOPEDIA
- QUEIMADOS
- ATENCAO A OBESIDADE GRAVE
- ONCOLOGIA
- VIDEOCIRURGIAS
- ATENCAO A SAUDE OCULAR
- ATENCAO A SAUDE MENTAL
- HOSPITAL DIA
- DOR CRONICA
- PLANEJAMENTO FAMILIAR/ESTERELIZACAO
- CUIDADOS PROLONGADOS
- TERAPIA NUTRICIONAL
- REABILITACAO
- UNIDADE DE CUIDADOS INTERMEDIARIOS NEONATAL
- ATENCAO A SAUDE BUCAL
- INTERNACAO DOMICILIAR
- URGENCIA
- ATENCAO AO IDOSO
- CARDIOVASCULAR
- MATERNO INFANTIL
- PROGRAMA DA MAMOGRAFIA MÓVEL

- Response:
```json
[
	{
		// ???
	}
]
```

## Consulta de categorias de estabelecimentos existentes (para filtragem na consulta por coordenadas)

### TCU

Não disponível

### SUSquare

- Endpoint: GET /estabelecimentos/categorias 

Criar documentos no MongoDB:
- HOSPITAL
- POSTO DE SAÚDE
- URGÊNCIA
- SAMU
- FARMÁCIA
- CLÍNICA
- CONSULTÓRIO
- LABORATÓRIO
- APOIO À SAÚDE
- ATENÇÃO ESPECÍFICA
- UNIDADE ADMINISTRATIVA
- ATENDIMENTO DOMICILIAR


- Response:
```json
[
	{
		// ???
	}
]
```

# ATENDIMENTOS

## Criar um atendimento

### SUSquare

- Endpoint: POST /atendimentos
- Request:
```json
{
   “codUnidade”: “String”,
   “checkInMetodo”: “georef|gps|manual”,
   “checkInLatitude”: float,
   “checkInLongitude”: float,
   “dispositivoModelo”: “String”,
   “dispositivoMarca”: “String”,
   “dispositivoSO”: “String”
}
```

- Response:
```json
{
	“idAtendimento”: “String”,
	“codUnidade”: “String”,
	“checkIn”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
	“checkInMetodo”: “georef|gps|manual”,
	“checkInAtrasoPush”: int,
	“checkInLatitude”: float,
	“checkInLongitude”: float,
	“dispositivoModelo”: “String”,
	“dispositivoMarca”: “String”,
	“dispositivoSO”: String”
}
```

### TCU

Não disponível

## Consulta geral de atendimentos

### TCU

Não disponível

### SUSquare

- Endpoint: GET /atendimentos
- Query parameters:
  - 
- Response:
```json
[
   {
      “idUsuario”: “String”,
      “idAtendimento”: “String”,
      “codUnidade”: “String”,
      “checkIn”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
      “checkInMetodo”: “georef|gps|manual”,
      “checkInLatitude”: float,
      “checkInLongitude”: float,
      “checkOut”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
      “checkOutMetodo”: “georef|gps|manual”,
      “checkOutLatitude”: float,
      “checkOutLongitude”: float,
      “dispositivoModelo”: “String”,
      “dispositivoMarca”: “String”,
      “dispositivoSO”: “String”
         “etapas”: [
            //…
         ]
   },
   {
      // ...
   }
]
```

## Consultar meus atendimentos

### TCU

Não disponível

### SUSquare

- Endpoint: GET /eu/atendimentos
- Query parameters:
  - 
- Response:
```json
[
   {
      “idAtendimento”: “String”,
      “codUnidade”: “String”,
      “checkIn”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
      “checkInMetodo”: “georef|gps|manual”,
      “checkInLatitude”: float,
      “checkInLongitude”: float,
      “checkOut”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
      “checkOutMetodo”: “georef|gps|manual”,
      “checkOutLatitude”: float,
      “checkOutLongitude”: float,
      “dispositivoModelo”: “String”,
      “dispositivoMarca”: “String”,
      “dispositivoSO”: String”
      “etapas”: [
         //….
      ]
   },
   {
      // …
   }
]
```

## Consultar atendimentos pelo seu identificador

### TCU

Não disponível

### SUSquare

- Endpoint: GET /atendimentos/{idAtendimento}
- Query parameters:
  - 
- Response:
```json
{
   “idUsuario”: “String”,
   “codUnidade”: “String”,
   “checkIn”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
   “checkInMetodo”: “georef|gps|manual”,
   “checkInLatitude”: float,
   “checkInLongitude”: float,
   “checkOut”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
   “checkOutMetodo”: “georef|gps|manual”,
   “checkOutLatitude”: float,
   “checkOutLongitude”: float,
   “dispositivoModelo”: “String”,
   “dispositivoMarca”: “String”,
   “dispositivoSO”: String”
   “etapas”: [
      //….
   ]
}
```

## Realizar check out de um atendimento

### TCU

Não disponível

### SUSquare

- Endpoint: POST /atendimentos/{idAtendimento}/checkout
- Request:
```json
{
   “checkOutMetodo”: “georef|gps|manual”,
   “checkOutLatitude”: float,
   “checkOutLongitude”: float
}
```
- Response:
```json
{
   “codUnidade”: “String”,
   “checkIn”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
   “checkInMetodo”: “georef|gps|manual”,
   “checkInLatitude”: float,
   “checkInLongitude”: float,
   “checkOut”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
   “checkOutMetodo”: “georef|gps|manual”,
   “checkOutLatitude”: float,
   “checkOutLongitude”: float,
   “dispositivoModelo”: “String”,
   “dispositivoMarca”: “String”,
   “dispositivoSO”: String”,
   “etapas”: [  
      //…
   ]
}
```

## Excluir um atendimento

### TCU

Não disponível

### SUSquare

- Endpoint: DELETE /atendimentos/{idAtendimento}

# ETAPAS DE ATENDIMENTOS

## Criar uma etapa em um atendimento

### TCU

Não disponível

### SUSquare

- Endpoint: POST /atendimentos/{idAtendimento}/etapas
- Request:
```json
{
   “descricao”: “String”
   “cliente_timestamp: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”	
}
```
- Response:
```json
{
   “idEtapa”: String,
   “timestamp”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
   “cliente_timestamp”: “%YYYY-%MM-%DDT%HH:%mm:%SSZ”,
   “descricao”: “String” 
}
```

## Excluir uma etapa de um atendimento

### TCU

Não disponível

### SUSquare

- Endpoint: DELETE /atendimentos/{idAtendimento}/etapas/{idEtapa}

# ETAPAS DO ATENDIMENTO

## Excluir uma etapa de um atendimento

### TCU

Não disponível

### SUSquare

- Endpoint: DELETE /atendimentos/{idAtendimento}/etapas/{idEtapa}
- Request:
```json
[
	{
		// ???
	}
]
```

# ESPECIALIDADES

## Consulta de especialidades existentes (para consulta de estabelecimentos por especialidade)

### TCU

Não disponível

### SUSquare

- Endpoint: GET /estabelecimentos/especialidades 

Criar documentos no MongoDB:
- DST/AIDS
- NEFROLOGIA
- OSTEOGENESIS IMPERFECTA
- TRANSEXUALIZADOR
- NEUROLOGIA/NEUROCIRURGIA
- PNEUMOLOGIA
- TRANSPLANTES
- ATENCAO A SAUDE AUDITIVA
- UNIDADE TERAPIA INTENSIVA
- TRAUMATO-ORTOPEDIA
- QUEIMADOS
- ATENCAO A OBESIDADE GRAVE
- ONCOLOGIA
- VIDEOCIRURGIAS
- ATENCAO A SAUDE OCULAR
- ATENCAO A SAUDE MENTAL
- HOSPITAL DIA
- DOR CRONICA
- PLANEJAMENTO FAMILIAR/ESTERELIZACAO
- CUIDADOS PROLONGADOS
- TERAPIA NUTRICIONAL
- REABILITACAO
- UNIDADE DE CUIDADOS INTERMEDIARIOS NEONATAL
- ATENCAO A SAUDE BUCAL
- INTERNACAO DOMICILIAR
- URGENCIA
- ATENCAO AO IDOSO
- CARDIOVASCULAR
- MATERNO INFANTIL
- PROGRAMA DA MAMOGRAFIA MÓVEL

- Response:
```json
[
	{
		// ???
	}
]
```

# CATEGORIAS DE ESTABELECIMENTOS

## Consulta de categorias de estabelecimentos existentes (para filtragem na consulta por coordenadas)

### TCU

Não disponível

### SUSquare

- Endpoint: GET /estabelecimentos/categorias 

Criar documentos no MongoDB:
- HOSPITAL
- POSTO DE SAÚDE
- URGÊNCIA
- SAMU
- FARMÁCIA
- CLÍNICA
- CONSULTÓRIO
- LABORATÓRIO
- APOIO À SAÚDE
- ATENÇÃO ESPECÍFICA
- UNIDADE ADMINISTRATIVA
- ATENDIMENTO DOMICILIAR


- Response:
```json
[
	{
		// ???
	}
]
```

# MUNICÍPIOS

## Consulta de municípios (NÃO MVP)

### TCU

Não disponível

### SUSquare

- Endpoint: GET /municipios

Criar documentos no MongoDB:
- ???

# TRATAMENTO DE ERROS

- Response:
```json
{
	"codigo": "1",
	"descricao": "Deu erro"
}
```
