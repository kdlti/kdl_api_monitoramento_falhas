# Api de Integração Sistema KDL - Incluir SIMCON

### KDL API REST
*versão 1.0.0*

Este endpoint cadastra um novo SIMCON no sistema do usuário autenticado. Opcionalmente, também registra a etiqueta do SIMCON.

| Método | URI                          | Exemplo                                  |
| ------ |------------------------------|:-----------------------------------------|
| POST   | `/incluir-simcon/{version}`  | https://url/incluir-simcon/v1            |

## Autenticação

Para acessar este endpoint, é necessário incluir o token de autenticação no header da requisição. Consulte o arquivo `autenticacao.md` para saber como obter o token. O token determina o usuário e o banco de dados utilizados.

```
Authorization: Bearer <token>
Content-Type: application/json
```

## 📝 Exemplo de Uso

##### Exemplo de uso em Python

```python
import requests

headers = {
    "Authorization": "Bearer <token>",
    "Content-Type": "application/json"
}

simcon_data = {
    "simcon": 1234567,
    "latitude": -23.5505,
    "longitude": -46.6333,
    "etiqueta": "IP0170354",
    "sub": "SUB1",
    "obs": "Instalado em 20/12"
}

response = requests.post(
    url="https://url/incluir-simcon/v1",
    headers=headers,
    json=simcon_data
)

print(response.status_code)  # 200
print(response.json())
```

##### Exemplo cURL

```bash
curl -X POST https://simcidadesinteligentes.com.br:44300/incluir-simcon/v1 \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"simcon":1234567,"latitude":-23.5505,"longitude":-46.6333,"etiqueta":"IP0170354"}'
```

> Substitua `<token>` pelo token obtido no processo de autenticação.

##### Parâmetros da URL:
| Identificador | Tipo     | Obrigatório | Descrição                              |
|---------------|----------|:-----------:|:---------------------------------------|
| version       | `string` | **Sim**     | Versão da API (ex: v1)                 |

##### Parâmetros do Body:
| Identificador | Tipo               | Obrigatório | Descrição                                           |
|---------------|--------------------|:-----------:|:----------------------------------------------------|
| simcon        | `int` ou `string`  | **Sim**     | Número do SIMCON, exatamente 7 dígitos numéricos    |
| latitude      | `float`            | **Sim**     | Latitude da localização (diferente de 0)            |
| longitude     | `float`            | **Sim**     | Longitude da localização (diferente de 0)           |
| etiqueta      | `string`           | Não         | Etiqueta do poste                                   |
| sub           | `string`           | Não         | Subprefeitura                                       |
| obs           | `string`           | Não         | Observações                                         |

## ⚙️ Como Funciona

1. Valida os dados e identifica usuário e banco pelo token.
2. Procura um canal de envio livre (`atualizacao` com `resp >= 2`). Se não houver, responde `503`.
3. Envia o comando de inclusão e aguarda a resposta do sistema por até cerca de 60 segundos.
4. Se a resposta for `2` ou `5`, o SIMCON foi incluído. Se `etiqueta`, `sub` ou `obs` foram informados, grava o registro em `simucsaux` com o `nsercon` preenchido e o `nserlum` vazio.
5. Registra a operação em `logs/inclusao_simcon_<data>.csv`.

## 🏷️ Regras da Etiqueta

- A mesma etiqueta pode existir em um SIMUC e em um SIMCON (mesmo poste).
- Dois SIMCONs ativos **não** podem ter a mesma etiqueta. Nesse caso o SIMCON é incluído, mas a etiqueta não, e `etiqueta_status` informa isso.
- Se houver mais de um poste parecido no cadastro de postes, a etiqueta recebe sufixo `A`, `B`, `C`... conforme as etiquetas de SIMCON já existentes.
- Em caso de falha no processamento da etiqueta, o SIMCON permanece incluído.

## ✅ Resposta de Sucesso (200)

```json
{
    "data": {
        "success": true,
        "status": "sucesso",
        "message": "✅ SIMCON incluído com sucesso",
        "codigo": 2,
        "simcon": 1234567,
        "processed_at": "2026-12-20T10:30:00Z",
        "etiqueta_status": "Etiqueta cadastrada com sucesso"
    },
    "success": true,
    "elapsed_time": "3.1s"
}
```

> `etiqueta_status` só aparece se `etiqueta`, `sub` ou `obs` foram enviados.

## 📊 Dicionário de Resultados

##### Bloco PRINCIPAL:
| Identificador | Tipo     | Descrição                                 |
|:--------------|----------|:------------------------------------------|
| data          | `object` | Resultado da inclusão do SIMCON           |
| success       | `bool`   | Status de sucesso/falha da interação      |
| elapsed_time  | `string` | Tempo de duração da execução              |
| error         | `string` | Descrição do erro (somente em falhas)     |

##### Bloco DATA:
| Identificador     | Tipo     | Descrição                                              |
|:------------------|----------|:-------------------------------------------------------|
| success           | `bool`   | Indica se o SIMCON foi incluído com sucesso            |
| status            | `string` | Status da operação (`sucesso`, `falha`, `timeout`)     |
| message           | `string` | Mensagem descritiva do resultado                       |
| codigo            | `int`    | Código de resposta do sistema                          |
| simcon            | `int`    | Número do SIMCON                                       |
| processed_at      | `string` | Timestamp do processamento                             |
| etiqueta_status   | `string` | Status do processamento de etiqueta (opcional)         |

## 📊 Códigos de Resposta

| Código | Descrição                                   |
|:-------|:--------------------------------------------|
| 2      | ✅ SIMCON incluído com sucesso              |
| 5      | ✅ SIMCON incluído com sucesso              |
| outros | ❌ Falha ao cadastrar SIMCON (código N)     |

## ❌ Códigos de Erro

| HTTP | Quando                                                                                              |
|:-----|:----------------------------------------------------------------------------------------------------|
| 400  | JSON inválido, SIMCON sem 7 dígitos numéricos, latitude ou longitude ausente ou 0                   |
| 401  | Token ausente ou inválido                                                                           |
| 404  | O sistema não atualizou nenhum registro ("SIMCON não cadastrado")                                   |
| 408  | Sem resposta do sistema no tempo limite (`status: "timeout"`)                                       |
| 500  | O sistema respondeu com falha (`status: "falha"`, código diferente de 2 e 5, mensagem "Falha ao cadastrar SIMCON (código N)") |
| 503  | Nenhum canal de envio disponível no momento; tentar novamente mais tarde                            |

### Formatos de Erro

Erros de validação (`400` e `401`) vêm no formato simples:

```json
{
    "status": "erro",
    "message": "SIMCON deve ter exatamente 7 dígitos numéricos",
    "success": false
}
```

Demais erros vêm no formato:

```json
{
    "data": {
        "success": false,
        "status": "timeout"
    },
    "success": false,
    "elapsed_time": "60.0s",
    "error": "Sem resposta do sistema no tempo limite"
}
```

## 📝 Boas Práticas
1. Envie o `simcon` com exatamente 7 dígitos numéricos.
2. Em caso de `503`, aguarde e tente novamente mais tarde.
3. Em caso de `408`, confirme o estado do SIMCON antes de repetir a requisição.
4. Monitore `etiqueta_status` para confirmar o resultado do processamento da etiqueta.
