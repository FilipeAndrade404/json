# Comparação JSON x Protobuf

Alunos: Filipe Andrade Martins e Lucas Jesus

Este documento compara as duas representações do mesmo objeto `Aluno` usadas no projeto: o JSON gerado pelo Jackson (resposta da API REST) e a mensagem binária gerada pelo Protobuf a partir de `src/main/proto/aluno.proto`.

## 1. O mesmo aluno nos dois formatos

**JSON** (62 bytes, UTF-8, sem espaços):

```json
{"id":1,"nome":"Ana Silva","curso":"Ciência da Computação"}
```

**Protobuf** (39 bytes, exibido em hexadecimal):

```
08 01                                   -> campo 1 (id)    = 1
12 09 41 6e 61 20 53 69 6c 76 61        -> campo 2 (nome)  = "Ana Silva"
1a 18 43 69 c3 aa 6e 63 69 61 20 ...    -> campo 3 (curso) = "Ciência da Computação"
```

No JSON, cada mensagem repete os nomes `"id"`, `"nome"` e `"curso"`, além de aspas, dois-pontos, vírgulas e chaves. No Protobuf, cada campo é identificado por um único byte (número do campo + tipo), seguido do tamanho e do valor. Os nomes dos campos ficam apenas no `.proto`, não no payload.

## 2. Tabela comparativa

| Critério | JSON | Protobuf |
| --- | --- | --- |
| **Legibilidade** | Alta. É texto, com nomes de campos; pode ser lido e editado no navegador, no Postman, com `curl` ou em qualquer editor. | Baixa para humanos. É binário; para entender o conteúdo é preciso do `.proto` e de uma ferramenta (por exemplo `protoc --decode`). |
| **Tamanho** | Maior: repete os nomes dos campos e a pontuação em toda mensagem; números são escritos como texto. | Menor: campos identificados por números, inteiros em *varint* (o `id` 1 ocupa 1 byte) e sem delimitadores textuais. |
| **Dependência de esquema** | Não exige esquema para ser lido: qualquer cliente faz o *parse*. Um esquema (JSON Schema/OpenAPI) é opcional, para documentação e validação. | Exige o esquema (`.proto`) compartilhado entre as partes. Sem ele, os bytes viram apenas "campo 2 = texto", sem nome nem significado. |
| **Tipagem** | Tipos limitados (string, número, booleano, objeto, lista, null); a validação fica a cargo da aplicação. | Tipos definidos no contrato (`int64`, `string`...) e classes geradas automaticamente (`AlunoProtos`). |
| **Evolução do contrato** | Flexível, mas renomear ou mudar o tipo de um campo pode quebrar clientes sem aviso. | Campos novos são ignorados por versões antigas; é preciso manter os números dos campos e reservar (`reserved`) os removidos. |
| **Ferramentas e suporte** | Nativo em navegadores e praticamente em toda linguagem; padrão em APIs REST. | Requer biblioteca e compilador `protoc` (no projeto, via plugin Maven); pouco suporte direto em navegadores. |

## 3. Medição de tamanho no projeto

Valores calculados com a mesma lógica de `ComparacaoSerializacao` (JSON compacto em UTF-8 x `toByteArray()` do Protobuf), considerando só o corpo da mensagem, sem cabeçalhos HTTP nem compressão:

| Aluno (id, nome, curso) | JSON | Protobuf | Redução |
| --- | ---: | ---: | ---: |
| 1, Ana Silva, Ciência da Computação | 62 B | 39 B | 37,1% |
| 42, Lucas Jesus, Engenharia de Software | 63 B | 39 B | 38,1% |
| 123456, Maria Aparecida dos Santos Oliveira, Sistemas de Informação | 93 B | 67 B | 28,0% |
| 7, Bo, TI | 33 B | 10 B | 69,7% |

**Observações:**

- A economia é maior quando os valores são curtos, porque o "custo fixo" do JSON (nomes dos campos e pontuação, cerca de 23 bytes neste objeto) pesa mais.
- Com textos longos, a diferença diminui em porcentagem: o texto em si ocupa praticamente o mesmo espaço nos dois formatos (ambos usam UTF-8).
- Em listas com muitos alunos, o JSON repete os nomes dos campos em cada item, então a vantagem do Protobuf se mantém por registro.
- Com compressão (gzip) no HTTP, a diferença costuma cair, pois os nomes repetidos do JSON comprimem bem. A escolha deve ser feita medindo os dados reais da aplicação.

## 4. Quando usar cada formato em uma API REST

REST é um estilo de arquitetura e não obriga o uso de JSON. A mesma API pode oferecer os dois formatos, usando o cabeçalho `Content-Type` e a negociação de conteúdo (`Accept: application/json` ou `Accept: application/x-protobuf`).

### Usar JSON quando

- A API é **pública** ou consumida por terceiros que não controlamos: qualquer cliente consegue ler sem receber um arquivo de esquema.
- O cliente é um **navegador / front-end web**, que já trabalha com JSON nativamente.
- **Depuração e testes manuais** são importantes (Postman, `curl`, logs legíveis).
- O volume de dados é moderado e o tamanho do payload não é um gargalo, como no cadastro de alunos deste projeto.
- O formato dos dados muda com frequência ou é pouco estruturado.

### Usar Protobuf quando

- A comunicação é **entre serviços internos** (microsserviços) ou com clientes controlados pela mesma equipe, que podem compartilhar o `.proto`.
- Há **alto volume de mensagens** ou restrição de banda: aplicativos móveis em redes lentas, IoT, telemetria, sincronização de grandes listas.
- Se deseja um **contrato tipado** e classes geradas automaticamente em várias linguagens, reduzindo erros de integração.
- Desempenho de serialização e desserialização é crítico.

### Resumo

| Cenário | Formato indicado |
| --- | --- |
| API pública / integração com parceiros | JSON |
| Front-end web no navegador | JSON |
| Prototipação, testes e depuração | JSON |
| Microsserviços internos com alto tráfego | Protobuf |
| App móvel ou IoT com banda limitada | Protobuf |
| API que precisa atender os dois públicos | Ambos, via negociação de conteúdo |

Neste projeto, a API HTTP responde em JSON por ser simples de testar e consumir, e o Protobuf é usado para demonstrar a serialização binária e medir a diferença de tamanho.
