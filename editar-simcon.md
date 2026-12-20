# Api de Integração Sistema KDL - Editar SIMCON

### KDL API REST
*versão 1.0.0*

Este endpoint altera as coordenadas de um SIMCON já cadastrado e, opcionalmente, sua etiqueta, subprefeitura e observações.

| Método | URI                         | Exemplo                            |
| ------ |-----------------------------|:-----------------------------------|
| PUT    | `/editar-simcon/{version}`  | https://url/editar-simcon/v1       |

## Autenticação

Para acessar este endpoint, é necessário incluir o token de autenticação no header da requisição. Consulte o arquivo `autenticacao.md` para saber como obter o token.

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
    "latitude": -23.5506,
    "longitude": -46.6334,
    "etiqueta": "IP0170354"
}

response = requests.put(
    url="https://url/editar-simcon/v1",
    headers=headers,
    json=simcon_data
)

print(response.status_code)  # 200
print(response.json())
```

> Substitua `<token>` pelo token obtido no processo de autenticação.

##### Parâmetros da URL:
| Identificador | Tipo     | Obrigatório | Descrição                  |
|---------------|----------|:-----------:|:---------------------------|
| version       | `string` | **Sim**     | Versão da API (ex: v1)     |

##### Parâmetros do Body:
| Identificador | Tipo     | Obrigatório | Descrição                                                                                         |
|---------------|----------|:-----------:|:--------------------------------------------------------------------------------------------------|
| simcon        | `int`    | **Sim**     | Número do SIMCON, 7 dígitos; precisa existir e pertencer ao usuário                               |
| latitude      | `float`  | **Sim**     | Nova latitude (diferente de 0)                                                                    |
| longitude     | `float`  | **Sim**     | Nova longitude (diferente de 0)                                                                   |
| etiqueta      | `string` | Não         | Nova etiqueta. Não pode estar em uso por outro SIMCON ativo (pode repetir em um SIMUC)            |
| sub           | `string` | Não         | Subprefeitura                                                                                     |
| obs           | `string` | Não         | Observações                                                                                       |

> Campos de etiqueta (`etiqueta`, `sub`, `obs`) não enviados mantêm o valor atual. O histórico anterior fica guardado.

## ⚙️ Como Funciona

1. Confere se o SIMCON existe e pertence ao usuário.
2. Envia o comando de edição.
3. Aguarda a resposta do sistema por até cerca de 60 segundos (resposta `2` ou `5` = sucesso).
4. No sucesso, atualiza a etiqueta, se enviada.
5. A resposta traz `etiqueta_status`.

## ✅ Resposta de Sucesso (200)

```json
{
    "data": {
        "success": true,
        "status": "sucesso",
        "message": "✅ SIMCON editado com sucesso",
        "codigo": 2,
        "simcon": 1234567,
        "processed_at": "2026-12-20T10:30:00Z",
        "etiqueta_status": "Etiqueta editada com sucesso"
    },
    "success": true,
    "elapsed_time": "3.0s"
}
```

## 📊 Dicionário de Resultados

##### Bloco PRINCIPAL:
| Identificador | Tipo     | Descrição                                 |
|:--------------|----------|:------------------------------------------|
| data          | `object` | Resultado da edição do SIMCON             |
| success       | `bool`   | Status de sucesso/falha da interação      |
| elapsed_time  | `string` | Tempo de duração da execução              |
| error         | `string` | Descrição do erro (somente em falhas)     |

##### Bloco DATA:
| Identificador     | Tipo     | Descrição                                        |
|:------------------|----------|:-------------------------------------------------|
| success           | `bool`   | Indica se o SIMCON foi editado com sucesso       |
| status            | `string` | Status da operação (`sucesso`, `falha`, `timeout`) |
| message           | `string` | Mensagem descritiva do resultado                 |
| codigo            | `int`    | Código de resposta do sistema                    |
| simcon            | `int`    | Número do SIMCON                                 |
| processed_at      | `string` | Timestamp do processamento                       |
| etiqueta_status   | `string` | Status do processamento de etiqueta              |

## 📊 Códigos de Resposta

| Código | Descrição                          |
|:-------|:-----------------------------------|
| 2      | ✅ SIMCON editado com sucesso      |
| 5      | ✅ SIMCON editado com sucesso      |
| outros | ❌ Falha na edição do SIMCON       |

## ❌ Códigos de Erro

| HTTP | Quando                                                                                                   |
|:-----|:---------------------------------------------------------------------------------------------------------|
| 400  | JSON inválido, SIMCON ou coordenadas inválidos                                                           |
| 401  | Token ausente ou inválido                                                                                |
| 404  | SIMCON não existe ou não pertence ao usuário                                                             |
| 408  | Tempo esgotado sem resposta do sistema                                                                   |
| 500  | O sistema respondeu com falha (`codigo` diferente de 2 e 5) ou "SIMCON não alterado"                     |
| 503  | Nenhum canal de envio disponível no momento; tentar novamente mais tarde                                 |

## 📝 Boas Práticas
1. Envie sempre `simcon`, `latitude` e `longitude` (obrigatórios).
2. Ao informar uma nova `etiqueta`, confirme que ela não está em uso por outro SIMCON ativo.
3. Em caso de `503`, aguarde e tente novamente mais tarde.
4. Monitore `etiqueta_status` para confirmar o resultado do processamento da etiqueta.
