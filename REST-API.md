Inicialmente a REST API do projeto SUSquare seria criada sobre camada de persistência em esquema lógico relacional implementado no PostgreSQL, a partir de um esquema conceitual ER desenvolvido durante o semestre 2016/1, pela turma 127 da disciplina 46520-04 - Modelagem e Projeto de Banco de Dados.

Posteriormente, quando o time tomou conhecimento da existência do [repositório do Git da REST API do TCU](https://github.com/AppCivicoPlataforma/AppCivico/blob/master/EstabelecimentosAPI.md#especialidades-habilitadas-disponíveis) e do [Desafio de Aplicativos Cívicos do TCU](https://github.com/agespucrs/susquare/wiki/Desafio-de-Aplicativos-C%C3%ADvicos-do-TCU), acabou-se por definir que a REST API operaria como um gateway para a API do TCU e implementaria somente as rotas que tratassem de funcionalidades específicas do SUSquare.

Os endpoints da REST API do TCU serão redirecionados para endpoints da REST API SUSquare.
- Base URI SUSquare (DEV): http://10.32.223.6/susquare/api
- Base URI SUSquare (HML): ???/susquare/api
- Base URI SUSquare (PRD): ???/susquare/api
- Base URI TCU: http://mobile-aceite.tcu.gov.br:80/mapa-da-saude/rest

# REST API SUSquare

## AUTENTICAÇÃO

Em função do tempo de implementação, a solução utilizará autenticação baseada em OAUTH 1.0 baseada na [API Digits do Twitter](www.digits.com).

O esquema de autenticação para endpoints que requeiram será o da figura abaixo.

![Autenticação OAuth 1.0 com Digits](https://github.com/agespucrs/susquare/blob/master/SUSquare/OAuth/2016-10-08%2012.45.05.jpg)

### Alternativa inicial abandonada em função do tempo

A aplicação inicialmente utilizaria autenticação baseada em OAUTH2, com grant type via "resource owner credentials":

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

## ESTABELECIMENTOS

### Consulta de estabelecimentos por pesquisa

- Endpoint: GET /estabelecimentos
- Requer autenticação: não
- Query parameters:
  - latitude=<latitude>
  - longitude=<longitude>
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
		"long": -51.22873,
		"tempo_medio_espera": 7200 // em segundos = 2h
	},
	{
		...
	}
]
```

Endpoints do TCU utilizados nesse endpoint SUSquare:
- Endpoint: GET /estabelecimentos/latitude/{latitude}/longitude/{longitude}/raio/{raio}
- Query parameters:
  - texto=<text> // Campo a ser utilizado para busca textual livre em cima dos dados contidos na descrição completa do estabelecimento, como por exemplo: especialidades, serviços e profissionais.
  - categoria=<categoria> // Campo utilizado para filtrar os estabelecimentos de saúde por categorias específicas. São elas: hospital, posto de saúde, urgência, samu, farmácia, clínica, consultório, laboratório, apoio à saúde, atenção específica, unidade administrativa, atendimento domiciliar. Apenas uma categoria pode ser pesquisada por vez.
  - campos=<lista de campos a retornar>
  - pagina=<pagina>
  - quantidade=<quantidade>

### Consulta de estabelecimentos por código

- Endpoint: GET /estabelecimentos/{codUnidade}
- Requer autenticação: não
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

Endpoints do TCU utilizados nesse endpoint SUSquare:
- Endpoint: GET /estabelecimentos/{codUnidade}
- Query parameters: não

### Consulta de profissionais de estabelecimento

- Endpoint: GET /estabelecimentos/{codUnidade}/profissionais
- Requer autenticação: não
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
		...
	}
]
```

Endpoints do TCU utilizados nesse endpoint SUSquare:
- Endpoint:
- Query parameters:

### Consulta de especialidades de estabelecimento

- Endpoint: GET /estabelecimentos/{codUnidade}/especialidades
- Requer autenticação: não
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
		...
	}
]
```

Endpoints do TCU utilizados nesse endpoint SUSquare:
- Endpoint:
- Query parameters:

### Consulta de serviços especializados de estabelecimento

- Endpoint: GET /estabelecimentos/{codUnidade}/servicos
- Requer autenticação: não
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
		...
	}
 ]
```

Endpoints do TCU utilizados nesse endpoint SUSquare:
- Endpoint:
- Query parameters:

# FAVORITOS

## Consulta de estabelecimentos favoritos do usuário

- Endpoint: GET /me/favoritos
- Requer autenticação: sim
- Query parameters: não
- Response:
```json
[
	{
		"idFavorito": "1",
		"codUnidade": "4314902778718"
	},
	{
		"idFavorito": "2",
		"codUnidade": "5478123564255"
	},
	{
		//...
	}
]
```

## Cadastro de estabelecimentos favoritos do usuário

- Endpoint: POST /me/favoritos
- Requer autenticação: sim
- Query parameters: não
- Request:
```json
{
	"codUnidade": "4314902778718"
}
```
- Response:
```json
{
	"idFavorito": "1",
	"codUnidade": "4314902778718"
}
```

## Exclusão de estabelecimentos favoritos do usuário

- Endpoint: DELETE /me/favoritos/{idFavorito}
- Requer autenticação: sim

# ATENDIMENTOS

## Criar um atendimento

- Endpoint: POST /atendimentos
- Requer autenticação: sim
- Request:
```json
{
	"codUnidade": "String",
	"checkInMetodo": "georef|gps|manual",
	"latCheckIn": double,
	"longCheckIn": double,
	"timestampCheckIn": string,
	"dispositivoModelo": "SM-G900MD",
	"dispositivoMarca": "Samsung",
	"dispositivoSisOp": "Android",
	"dispositivoSisOpVersao": "6.0.1"
}
```
- Response:
```json
{
	"idAtendimento": "String",
	"codUnidade": "String",
	"checkIn": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
	"checkInMetodo": "georef|gps|manual",
	"checkInAtrasoPush": int,
	"checkInLatitude": double,
	"checkInLongitude": double,
	"dispositivoModelo": "String",
	"dispositivoMarca": "String",
	"dispositivoSO": String"
}
```

## Consulta geral de atendimentos

- Endpoint: GET /atendimentos
- Requer autenticação: sim
- Query parameters:
  - codUnidade=<codUnidade>
  - timestampInicial=<timestamp inicial do intervalo a ser pesquisado - timestampCheckIn >= timestampInicial>
  - timestampFinal=<timestamp final do intervalo a ser pesquisado - timestampCheckOut <= timestampFinal>
- Response:
```json
[
	{
		"idUsuario": "String",
		"idAtendimento": "String",
		"codUnidade": "String",
		"checkIn": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
		"checkInMetodo": "georef|gps|manual",
		"checkInLatitude": double,
		"checkInLongitude": double,
		"checkOut": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
		"checkOutMetodo": "georef|gps|manual",
		"checkOutLatitude": double,
		"checkOutLongitude": double,
		"dispositivoModelo": "String",
		"dispositivoMarca": "String",
		"dispositivoSO": "String"
		"etapas":
		[
			...
		]
	},
	{
		...
	}
]
```

## Consultar meus atendimentos

- Endpoint: GET /eu/atendimentos
- Requer autenticação: sim
- Query parameters:
  - ???
- Response:
```json
[
	{
		"idAtendimento": "String",
		"codUnidade": "String",
		"checkIn": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
		"checkInMetodo": "georef|gps|manual",
		"checkInLatitude": double,
		"checkInLongitude": double,
		"checkOut": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
		"checkOutMetodo": "georef|gps|manual",
		"checkOutLatitude": double,
		"checkOutLongitude": double,
		"dispositivoModelo": "String",
		"dispositivoMarca": "String",
		"dispositivoSO": String"
		"etapas":
		[
			....
		]
	},
	{
		...
	}
]
```

## Consultar atendimentos pelo seu identificador

- Endpoint: GET /atendimentos/{idAtendimento}
- Requer autenticação: sim
- Query parameters:
  - 
- Response:
```json
{
	"idAtendimento": "String",
	"codUnidade": "String",
	"checkIn": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
	"checkInMetodo": "georef|gps|manual",
	"checkInLatitude": double,
	"checkInLongitude": double,
	"checkOut": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
	"checkOutMetodo": "georef|gps|manual",
	"checkOutLatitude": double,
	"checkOutLongitude": double,
	"dispositivoModelo": "String",
	"dispositivoMarca": "String",
	"dispositivoSO": String"
	"etapas":
	[
		....
	]
}
```

## Excluir um atendimento

- Endpoint: DELETE /atendimentos/{idAtendimento}
- Requer autenticação: sim

# ETAPAS DE ATENDIMENTOS

## Criar uma etapa em um atendimento

- Endpoint: POST /atendimentos/{idAtendimento}/etapas
- Requer autenticação: sim
- Request:
```json
{
	"descricao": "String"
	"cliente_timestamp: "%YYYY-%MM-%DDT%HH:%mm:%SSZ"	
}
```
- Response:
```json
{
	"idEtapa": String,
	"timestamp": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
	"cliente_timestamp": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
	"descricao": "String" 
}
```

## Realizar checkout de um atendimento

- Endpoint: POST /atendimentos/{idAtendimento}/checkout
- Requer autenticação: sim
- Request:
```json
{
	"checkOutMetodo": "georef|gps|manual",
	"checkOutLatitude": double,
	"checkOutLongitude": double
}
```
- Response:
```json
{
	"codUnidade": "String",
	"checkIn": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
	"checkInMetodo": "georef|gps|manual",
	"checkInLatitude": double,
	"checkInLongitude": double,
	"checkOut": "%YYYY-%MM-%DDT%HH:%mm:%SSZ",
	"checkOutMetodo": "georef|gps|manual",
	"checkOutLatitude": double,
	"checkOutLongitude": double,
	"dispositivoModelo": "String",
	"dispositivoMarca": "String",
	"dispositivoSO": String",
	"etapas":
	[  
		...
	]
}
```

## Excluir uma etapa de um atendimento

- Endpoint: DELETE /atendimentos/{idAtendimento}/etapas/{idEtapa}
- Requer autenticação: sim

# COMENTARIOS

## Registrar um comentário

- Endpoint: POST /atendimentos/{idAtendimento}/comentario
- Requer autenticação: sim
- Request:
```json
{
	"idAtendimento": "String",
	"tipoComentario": "C|E", // C=Crítica, E=elogio
	"comentario": "string",
	"imagens":
	[
		{
			"imagem":<base64 da imagem>
		},
		{
			"imagem":<base64 da imagem>
		},
		...
	]
	"timestampComentario": string
}
```
- Response:
```json
{
	...
}
```

# AVALIACOES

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

# AGENDAMENTOS

## Solicitar um agendamento

- Endpoint: POST /agendamentos
- Requer autenticação: sim

## Listar os meus agendamentos

- Endpoint: GET /eu/agendamentos
- Requer autenticação: sim

## Listar os agendamentos de um usuário

- Endpoint: GET /agendamentos/{idUsuario}
- Requer autenticação: sim

## Definir a data e hora confirmadas do agendamento

- Endpoint: PUT /agendamentos/{idAgendamento}
- Requer autenticação: sim

## Cancelar um agendamento

- Endpoint: DELETE /agendamentos/{idAgendamento}
- Requer autenticação: sim

# ESPECIALIDADES

## Consulta de especialidades existentes (para consulta de estabelecimentos por especialidade)

- Endpoint: GET /estabelecimentos/especialidades 
- Requer autenticação: não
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
		...
	}
]
```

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

# CATEGORIAS

## Consulta de categorias de estabelecimentos existentes (para filtragem na consulta por coordenadas)

- Endpoint: GET /estabelecimentos/categorias 
- Requer autenticação: não
- Query parameters: não
- Response:
```json
[
	{
		"descricaoCategoria":"HOSPITAL"
	},
	{
		"descricaoCategoria":"POSTO DE SAÚDE"
	},
	{
		"descricaoCategoria":"URGÊNCIA"
	},
	{
		"descricaoCategoria":"SAMU"
	},
	{
		"descricaoCategoria":"FARMÁCIA"
	},
	{
		"descricaoCategoria":"CLÍNICA"
	},
	{
		"descricaoCategoria":"CONSULTÓRIO"
	},
	{
		"descricaoCategoria":"LABORATÓRIO"
	},
	{
		"descricaoCategoria":"APOIO À SAÚDE"
	},
	{
		"descricaoCategoria":"ATENÇÃO ESPECÍFICA"
	},
	{
		"descricaoCategoria":"UNIDADE ADMINISTRATIVA"
	},
	{
		"descricaoCategoria":"ATENDIMENTO DOMICILIAR"
	}
]
```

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

# MUNICÍPIOS

## Consulta de municípios (NÃO MVP)

- Endpoint: GET /municipios
- Requer autenticação: não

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

# TCU

Abaixo são descritos os endpoints disponíveis na REST API do TCU e que serão chamados pela REST API do SUSquare.

## ESTABELECIMENTOS

### Consulta geral de estabelecimentos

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
		...
	}
]
```

### Consulta de estabelecimentos por coordenadas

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
		...
	}
]
```

### Consulta de estabelecimentos por código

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

### Consulta de profissionais do estabelecimento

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
		...
	}
]
```

### Consulta de especialidades do estabelecimento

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
		...
	}
]
```

### Consulta de serviços especializados oferecidos pelo estabelecimento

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
		...
	}
 ]
```
