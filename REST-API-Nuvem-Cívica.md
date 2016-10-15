## Marcação de um estabelecimento favorito

### Criação da postagem

```json
POST /rest/postagens
{
  "autor": {
    "codPessoa": 1744 // código do usuário na nuvem cívica
  },
  "codObjetoDestino": 4314902237601, // código do estabelecimento de saúde (codUnidade)
  "codTipoObjetoDestino": 85,
  "latitude": -30.036588,
  "longitude": -51.209567,
  "tipo": {
    "codTipoPostagem": 211
  }
}
```

```json
GET postagens/1681
{
  "codPostagem": 1681,
  "dataHoraPostagem": "2016-10-15T14:32:38BRT",
  "codAutor": 1744,
  "conteudos": [],
  "codObjetoDestino": 4314902237601,
  "codTipoObjetoDestino": 85,
  "codTipoPostagem": 211,
  "latitude": -30.036588,
  "longitude": -51.209567,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1681"
    }
  ]
}
```

### Criação do conteúdo da postagem

```json
POST /postagens/1681/conteudos
{
  "JSON": "{\"codUnidade\": \"4314902237601\"}" // Hospital de Clínicas
}
```

```json
POST /postagens/1681/conteudos
{
  "JSON": "{\"codUnidade\": \"4314902265052\"}" // Hospital Fêmina
}
```

```json
GET /conteudos/1561
{
  "codConteudoPost": 1561,
  "postagem": {
    "codPostagem": 1681,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1681"
      }
    ]
  },
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1681/conteudos/1561"
    }
  ],
  "JSON": "{\"codUnidade\": \"4314902237601\"}"
}
```

### Consulta das postagens recuperando os favoritos de um usuário

```json
GET /postagens/1681
{
  "codPostagem": 1681,
  "dataHoraPostagem": "2016-10-15T14:32:38BRT",
  "codAutor": 1744,
  "conteudos": [],
  "codObjetoDestino": 4314902237601,
  "codTipoObjetoDestino": 85,
  "codTipoPostagem": 211,
  "latitude": -30.036588,
  "longitude": -51.209567,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1681"
    }
  ]
}
```

```json
GET /postagens/1681/conteudos/1561
{
  "codConteudoPost": 1561,
  "postagem": {
    "codPostagem": 1681,
    "links": [
      {
        "rel": "self",
        "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1681"
      }
    ]
  },
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/postagens/1681/conteudos/1561"
    }
  ],
  "JSON": "{\"codUnidade\": \"4314902237601\"}"
}
```

## Exclusão de um favorito

```json
DELETE /postagens/1681/conteudos/1561
```

## Exclusão de todos os favoritos

```json
DELETE /postagens/1681
```

### Pré-Requisitos

#### Cadastro de um tipo de objeto

```json
POST /tipos-objeto
{
  "descricao": "estabelecimento-favorito",
  "ownerTabelaObjeto": "susquare",
  "tabelaObjeto": "estabelecimento"
}
```

```json
GET /tipos-objeto/85
{
  "cod": 85,
  "descricao": "estabelecimento-favorito",
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-objeto/85"
    }
  ]
}
```

#### Cadastro de um tipo de postagem associada a esse tipo de objeto

```json
POST /tipos-postagem
{
  "codAplicativo": 348,
  "codTipoObjetoDestino": 85,
  "descricao": "estabelecimento-favorito",
  "textoFormatoJson": "Armazena o código dos estabelecimento de saúde que o usuário definiu como favorito. Formato do JSON: {\"codUnidade\": {codUnidade}}"
}
```

```json
GET /tipos-postagem
{
  "cod": 211,
  "descricao": "estabelecimento-favorito",
  "textoFormatoJson": "Armazena o código dos estabelecimento de saúde que o usuário definiu como favorito. Formato do JSON: {\"codUnidade\": {codUnidade}}",
  "dataHoraCriacao": "2016-10-15T14:26:18BRT",
  "codTipoObjetoDestino": 85,
  "links": [
    {
      "rel": "self",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/tipos-postagem/211"
    },
    {
      "rel": "aplicativo",
      "href": "http://mobile-aceite.tcu.gov.br/appCivicoRS/rest/aplicativos/348"
    }
  ]
}
```
