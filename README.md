# Documentação do Serviço SOAP — `Service1` (WSDL)
[Serviço](http://148.69.119.108:10209/margeral/mainservice.asmx)
## 1) Visão geral

Este WSDL define um serviço web **ASMX/SOAP** com o namespace `http://tempuri.org/` e quatro formas de acesso:

* **SOAP 1.1** (`Service1Soap`)
* **SOAP 1.2** (`Service1Soap12`)
* **HTTP GET** (`Service1HttpGet`) — devolve XML (muitas vezes em **DataTable/DiffGram**)
* **HTTP POST** (`Service1HttpPost`) — semelhante ao GET mas via POST form-urlencoded

**Endpoint (base):**
`http://148.69.119.108:10209/margeral/mainservice.asmx`

**SOAPAction (padrão):**
`http://tempuri.org/<NomeOperacao>`

---

## 2) Portas / Bindings disponíveis

### 2.1 SOAP 1.1

* **Port:** `Service1Soap`
* **Binding:** `Service1Soap`
* **Address:** `http://148.69.119.108:10209/margeral/mainservice.asmx`
* **Style:** document / literal

### 2.2 SOAP 1.2

* **Port:** `Service1Soap12`
* **Binding:** `Service1Soap12`
* **Address:** `http://148.69.119.108:10209/margeral/mainservice.asmx`
* **Style:** document / literal

### 2.3 HTTP GET

* **PortType:** `Service1HttpGet`
* **Binding:** `Service1HttpGet`
* **Address:** `http://148.69.119.108:10209/margeral/mainservice.asmx`
* Operações com `location="/<Operacao>"`

### 2.4 HTTP POST

* **PortType:** `Service1HttpPost`
* **Binding:** `Service1HttpPost`
* **Address:** `http://148.69.119.108:10209/margeral/mainservice.asmx`
* `Content-Type: application/x-www-form-urlencoded`

---

## 3) Operações (métodos) expostas

> Nota: No WSDL existem pares de operações com sufixo `_TYPE` e sem sufixo. Em SOAP, as respostas podem vir como tipos fortemente tipados (ex.: `TYPE_RESPOSTA_GENEREICA`) **ou** como `DataTable`/`DiffGram` (sobretudo nas variantes sem `_TYPE` e/ou via HTTP GET/POST).

### 3.1 `HelloWorld`

**Descrição:** teste simples de conectividade.
**Entrada:** sem parâmetros.
**Saída:** `string` (`HelloWorldResult`).

---

### 3.2 `DEBUG_CENTROS`

**Descrição:** operação de debug (aparentemente relacionada com “centros”).
**Entrada:** sem parâmetros.
**Saída:** `string` (`DEBUG_CENTROSResult`).

---

### 3.3 `Medidas_Pneumaticos`

**Entrada (request):**

* `Medida` (string, opcional)
* `Centro` (int, obrigatório)

**Saída (response):**

* Em SOAP: `Medidas_PneumaticosResult` como estrutura com `any` (típico de DataSet/DataTable em ASMX)
* Em HTTP GET/POST: `DataTable`

**Uso típico:** obter medidas de pneumáticos filtradas por medida e centro.

---

### 3.4 `DesmarcarInspeccao_TYPE`

**Entrada:**

* `codigo_desmarcacao` (string, opcional)
* `matricula` (string, opcional)

**Saída:**

* `TYPE_RESPOSTA_GENEREICA`

---

### 3.5 `ValidarMarcacao_TYPE`

**Entrada:**

* `codigo_desmarcacao` (string, opcional)
* `matricula` (string, opcional)

**Saída:**

* `TYPE_RESPOSTA_GENEREICA`

---

### 3.6 `DesmarcarInspeccao`

**Entrada:**

* `codigo_desmarcacao` (string, opcional)
* `matricula` (string, opcional)

**Saída:**

* `DataTable`/`DiffGram` (em SOAP vem embrulhado em `any`)

---

### 3.7 `DisponibilidadeDiaX_a_DiaY_TYPE`

**Entrada:**

* `DataDe` (dateTime, obrigatório)
* `DataAte` (dateTime, obrigatório)
* `numero_centro` (int, obrigatório)

**Saída:**

* `ArrayOfTYPE_DISPONIBILIDADE_DE_X_A_Y`

---

### 3.8 `DisponibilidadeDiaX_a_DiaY`

**Entrada:**

* `DataDe` (dateTime, obrigatório)
* `DataAte` (dateTime, obrigatório)
* `numero_centro` (int, obrigatório)

**Saída:**

* `DataTable`/`DiffGram`

---

### 3.9 `ConsultarMarcacoes_TYPE`

**Entrada:**

* `CodigoMarcacao` (string, opcional)
* `Matricula` (string, opcional)
* `DataMarcacao` (dateTime, obrigatório)

**Saída:**

* `TYPE_CONSULTAR_MARCACOES`

---

### 3.10 `ConsultarMarcacoes`

**Entrada:**

* `CodigoMarcacao` (string, opcional)
* `Matricula` (string, opcional)
* `DataMarcacao` (dateTime, obrigatório)

**Saída:**

* `DataTable`/`DiffGram`

---

### 3.11 `FichaInspeccaoValida_TYPE`

**Entrada:**

* `Matricula` (string, opcional)
* `Centro` (int, obrigatório)

**Saída:**

* `TYPE_FICHA_INSPECCAO`

---

### 3.12 `FichaInspeccaoValida`

**Entrada:**

* `Matricula` (string, opcional)
* `Centro` (int, obrigatório)

**Saída:**

* `DataTable`/`DiffGram`

---

### 3.13 `MarcarInspeccao_TYPE`

**Entrada:**

* `Centro` (int, obrigatório)
* `Tipo` (int, obrigatório)
* `Matricula` (string, opcional)
* `Marca` (string, opcional)
* `Modelo` (string, opcional)
* `Data` (dateTime, obrigatório)
* `Nome` (string, opcional)
* `Morada` (string, opcional)
* `Telefone` (string, opcional)
* `Email` (string, opcional)
* `Valida` (boolean, obrigatório)

**Saída:**

* `TYPE_MARCAR_INSPECCAO_RESULTADO`

---

### 3.14 `MarcarInspeccao`

**Entrada:** (mesmos campos do `_TYPE`)
**Saída:**

* `DataTable`/`DiffGram`

---

### 3.15 `MatriculaFalta_TYPE`

**Entrada:**

* `Centro` (int, obrigatório)
* `DE` (dateTime, obrigatório)
* `ATE` (dateTime, obrigatório)

**Saída:**

* `ArrayOfTYPE_LISTA_FALTAS`

---

### 3.16 `CalcularValidade`

**Entrada:**

* `DataM` (dateTime, obrigatório)
* `Categoria` (int, obrigatório)
* `Tipo` (int, obrigatório)

**Saída:**

* `dateTime`

---

### 3.17 `RegistarAviso`

**Entrada:**

* `Matricula` (string, opcional)
* `Nome` (string, opcional)
* `Telefone` (string, opcional)
* `Morada` (string, opcional)
* `email` (string, opcional) *(atenção: campo está em minúsculas no WSDL)*
* `ProximaInspecao` (dateTime, obrigatório)

**Saída:**

* `int` (RegistarAvisoResult)

---

## 4) Tipos de dados (Complex Types)

### 4.1 `TYPE_RESPOSTA_GENEREICA`

| Campo   | Tipo   | Obrigatório |
| ------- | ------ | ----------- |
| `ID`    | int    | Sim         |
| `TEXTO` | string | Não         |

---

### 4.2 `TYPE_DISPONIBILIDADE_DE_X_A_Y`

| Campo       | Tipo     | Obrigatório |
| ----------- | -------- | ----------- |
| `CENTRO`    | int      | Sim         |
| `HORAS`     | dateTime | Sim         |
| `VAGAS`     | int      | Sim         |
| `DEFINIDAS` | int      | Sim         |

`ArrayOfTYPE_DISPONIBILIDADE_DE_X_A_Y` é uma lista de `TYPE_DISPONIBILIDADE_DE_X_A_Y`.

---

### 4.3 `TYPE_CONSULTAR_MARCACOES`

| Campo             | Tipo     | Obrigatório |
| ----------------- | -------- | ----------- |
| `CENTRO`          | int      | Sim         |
| `CODIGO_MARCACAO` | string   | Não         |
| `DATA_MARCACAO`   | dateTime | Sim         |
| `DATA_INSPECAO`   | dateTime | Sim         |
| `MATRICULA`       | string   | Não         |
| `FEITO`           | boolean  | Sim         |

---

### 4.4 `TYPE_FICHA_INSPECCAO`

| Campo       | Tipo     | Obrigatório |
| ----------- | -------- | ----------- |
| `CENTRO`    | int      | Sim         |
| `DATAR`     | dateTime | Sim         |
| `DATAV`     | dateTime | Sim         |
| `MATRICULA` | string   | Não         |

---

### 4.5 `TYPE_MARCAR_INSPECCAO_RESULTADO`

| Campo             | Tipo     | Obrigatório |
| ----------------- | -------- | ----------- |
| `VALIDA`          | boolean  | Sim         |
| `CODIGO_MARCACAO` | string   | Não         |
| `DATA`            | dateTime | Sim         |
| `JAEXISTE`        | boolean  | Sim         |
| `ERRO`            | int      | Sim         |
| `ERROTEXTO`       | string   | Não         |

---

### 4.6 `TYPE_LISTA_FALTAS`

| Campo        | Tipo     | Obrigatório |
| ------------ | -------- | ----------- |
| `MATRICULA`  | string   | Não         |
| `VALIDADE`   | dateTime | Sim         |
| `NOME`       | string   | Não         |
| `MORADA`     | string   | Não         |
| `COD_POSTAL` | string   | Não         |
| `LOCALIDADE` | string   | Não         |
| `TELEFONE`   | string   | Não         |
| `EMAIL`      | string   | Não         |

`ArrayOfTYPE_LISTA_FALTAS` é uma lista de `TYPE_LISTA_FALTAS`.

---

## 5) Formatos de request/response

### 5.1 SOAP (geral)

* URL: `http://148.69.119.108:10209/margeral/mainservice.asmx`
* Header:

  * SOAP 1.1: `Content-Type: text/xml; charset=utf-8` + `SOAPAction: "http://tempuri.org/<Operacao>"`
  * SOAP 1.2: `Content-Type: application/soap+xml; charset=utf-8; action="http://tempuri.org/<Operacao>"`

---

## 6) Exemplos

### 6.1 Exemplo SOAP 1.1 — `HelloWorld`

**Request**

```xml
POST /margeral/mainservice.asmx HTTP/1.1
Host: 148.69.119.108:10209
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/HelloWorld"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <HelloWorld xmlns="http://tempuri.org/" />
  </soap:Body>
</soap:Envelope>
```

**Response (exemplo)**

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <HelloWorldResponse xmlns="http://tempuri.org/">
      <HelloWorldResult>...</HelloWorldResult>
    </HelloWorldResponse>
  </soap:Body>
</soap:Envelope>
```

---

### 6.2 Exemplo SOAP 1.1 — `MarcarInspeccao_TYPE`

**Request (estrutura)**

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <MarcarInspeccao_TYPE xmlns="http://tempuri.org/">
      <Centro>1</Centro>
      <Tipo>1</Tipo>
      <Matricula>AA-00-BB</Matricula>
      <Marca>...</Marca>
      <Modelo>...</Modelo>
      <Data>2026-02-12T10:30:00</Data>
      <Nome>...</Nome>
      <Morada>...</Morada>
      <Telefone>...</Telefone>
      <Email>...</Email>
      <Valida>true</Valida>
    </MarcarInspeccao_TYPE>
  </soap:Body>
</soap:Envelope>
```

**Response (estrutura)**

```xml
<MarcarInspeccao_TYPEResponse xmlns="http://tempuri.org/">
  <MarcarInspeccao_TYPEResult>
    <VALIDA>true</VALIDA>
    <CODIGO_MARCACAO>...</CODIGO_MARCACAO>
    <DATA>2026-02-12T10:30:00</DATA>
    <JAEXISTE>false</JAEXISTE>
    <ERRO>0</ERRO>
    <ERROTEXTO />
  </MarcarInspeccao_TYPEResult>
</MarcarInspeccao_TYPEResponse>
```

---

### 6.3 Exemplo HTTP GET — `DisponibilidadeDiaX_a_DiaY_TYPE`

**Request**

```http
GET /margeral/mainservice.asmx/DisponibilidadeDiaX_a_DiaY_TYPE?DataDe=2026-02-12T00:00:00&DataAte=2026-02-13T00:00:00&numero_centro=1 HTTP/1.1
Host: 148.69.119.108:10209
```

**Response**

* XML com `ArrayOfTYPE_DISPONIBILIDADE_DE_X_A_Y` (lista de registos com `CENTRO`, `HORAS`, `VAGAS`, `DEFINIDAS`)

---

## 7) Notas importantes (ASMX DataTable/DiffGram)

Várias respostas (sobretudo nas operações **sem `_TYPE`**) aparecem no WSDL como:

* `DataTable` **ou**
* `...Result` contendo `s:any` + um bloco `urn:schemas-microsoft-com:xml-diffgram-v1`

Isto é típico de serviços ASMX que devolvem **DataSet/DataTable** serializados. Na prática:

* Vais receber XML com um “schema” e um “diffgram” com as linhas.
* Para consumo em código, convém:

  * usar um cliente SOAP que suporte DataSet (em .NET é simples), **ou**
  * tratar o XML e extrair nós do `diffgram`.

