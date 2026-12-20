# Api de Integração Sistema KDL - Deletar SIMCON

### KDL API REST
*versão 1.0.0*

Este endpoint remove um SIMCON do sistema do usuário autenticado.

| Método | URI                          | Exemplo                            |
| ------ |------------------------------|:-----------------------------------|
| DELETE | `/deletar-simcon/{version}`  | https://url/deletar-simcon/v1      |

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
    "simcon": 1234567
}

response = requests.delete(
    url="https://url/deletar-simcon/v1",
    headers=headers,
    json=simcon_data
)

print(response.status_code)  # 200
print(response.json())
```

> Substitua `<token>` pelo token obtido no processo de autenticação.

> Este endpoint utiliza `DELETE` com corpo JSON, assim como o `deletar-simuc`.

##### Parâmetros da URL:
| Identificador | Tipo     | Obrigatório | Descrição                  |
|---------------|----------|:-----------:|:---------------------------|
| version       | `string` | **Sim**     | Versão da API (ex: v1)     |

##### Parâmetros do Body:
| Identificador | Tipo  | Obrigatório | Descrição                                                         |
|---------------|-------|:-----------:|:------------------------------------------------------------------|
| simcon        | `int` | **Sim**     | Número do SIMCON, 7 dígitos; precisa existir e pertencer ao usuário |

> Latitude e longitude **não** são exigidas.

## ⚙️ Como Funciona

1. Confere se o SIMCON existe e pertence ao usuário. Caso contrário, responde `404` sem utilizar um canal de envio.
2. Envia o comando de exclusão.
3. Aguarda a resposta do sistema por até cerca de 60 segundos (resposta `2` ou `5` = sucesso).
4. No sucesso, o registro de etiqueta ativo do SIMCON é encerrado e a etiqueta fica livre para uso por outro SIMCON.
5. Registra a operação em `logs/delecao_simcon_<data>.csv`, incluindo as coordenadas antigas.

> Diferente do `deletar-simuc`, em que a etiqueta só é encerrada se enviada no corpo, aqui o encerramento da etiqueta é feito sempre.

## ✅ Resposta de Sucesso (200)

```json
{
    "data": {
        "success": true,
        "status": "sucesso",
        "message": "✅ SIMCON deletado com sucesso",
        "codigo": 2,
        "simcon": 1234567,
        "processed_at": "2026-12-20T10:30:00Z",
        "etiqueta_status": "Etiqueta encerrada com sucesso"
    },
    "success": true,
    "elapsed_time": "3.0s"
}
```

> `etiqueta_status` só aparece se havia etiqueta ativa.

## 📊 Dicionário de Resultados

##### Bloco PRINCIPAL:
| Identificador | Tipo     | Descrição                                 |
|:--------------|----------|:------------------------------------------|
| data          | `object` | Resultado da exclusão do SIMCON           |
| success       | `bool`   | Status de sucesso/falha da interação      |
| elapsed_time  | `string` | Tempo de duração da execução              |
| error         | `string` | Descrição do erro (somente em falhas)     |

##### Bloco DATA:
| Identificador     | Tipo     | Descrição                                          |
|:------------------|----------|:---------------------------------------------------|
| success           | `bool`   | Indica se o SIMCON foi deletado com sucesso        |
| status            | `string` | Status da operação (`sucesso`, `falha`, `timeout`) |
| message           | `string` | Mensagem descritiva do resultado                   |
| codigo            | `int`    | Código de resposta do sistema                      |
| simcon            | `int`    | Número do SIMCON                                   |
| processed_at      | `string` | Timestamp do processamento                         |
| etiqueta_status   | `string` | Status do encerramento da etiqueta (opcional)      |

## 📊 Códigos de Resposta

| Código | Descrição                          |
|:-------|:-----------------------------------|
| 2      | ✅ SIMCON deletado com sucesso     |
| 5      | ✅ SIMCON deletado com sucesso     |
| outros | ❌ Falha na exclusão do SIMCON     |

## ❌ Códigos de Erro

| HTTP | Quando                                                                                                   |
|:-----|:---------------------------------------------------------------------------------------------------------|
| 400  | JSON ou SIMCON inválido                                                                                  |
| 401  | Token ausente ou inválido                                                                                |
| 404  | SIMCON não existe ou não pertence ao usuário                                                             |
| 408  | Tempo esgotado sem resposta do sistema                                                                   |
| 500  | O sistema respondeu com falha (`codigo` diferente de 2 e 5) ou "SIMCON não deletado"                     |
| 503  | Nenhum canal de envio disponível no momento; tentar novamente mais tarde                                 |

## 📝 Boas Práticas
1. Envie o `simcon` com exatamente 7 dígitos numéricos.
2. Em caso de `503`, aguarde e tente novamente mais tarde.
3. Em caso de `408`, confirme o estado do SIMCON antes de repetir a requisição.
4. Monitore `etiqueta_status` para confirmar que a etiqueta foi liberada.
