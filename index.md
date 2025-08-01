# Agente de IA para a Tilary

---

## Fluxo de Funcionamento do Agente de IA

### 1. Identificação da intenção do passageiro

O agente inicia a conversa com o passageiro e identifica se a intenção é:
- Solicitar um deslocamento
- Obter informações ou suporte (intenção não relacionada a deslocamento)

### 2. Solicitação de endereços

Caso o passageiro deseje solicitar um deslocamento, o agente pedirá:
- **Endereço de origem** (onde o motorista irá buscá-lo)
- **Endereço de destino** (local de chegada)

### 3. Confirmação dos endereços coletados

Após obter os endereços completos (incluindo rua, número, complemento, bairro), o agente confirma com o passageiro:

> "Confirma que deseja sair de **[Origem]** e ir para **[Destino]**?"

### 4. Correção de informações (se necessário)

Caso o passageiro informe que algum dado está incorreto:
- O agente solicitará novamente a informação incorreta
- Corrigirá o dado no registro antes de prosseguir

### 5. Envio do payload para a API da Tilary

Com todas as informações confirmadas, o agente envia um **payload JSON** ao endpoint da Tilary, no seguinte formato:

```json
{
  "name": "João Silva Santos",
  "phone": "85999998888",
  "origin": {
    "street": "Rua das Flores",
    "number": "123",
    "complement": "Apartamento 45",
    "neighborhood": "Aldeota"
  },
  "destination": {
    "street": "Avenida Beira Mar",
    "number": "2500",
    "complement": "Bloco B, Sala 1001",
    "neighborhood": "Meireles"
  }
}
```

## Retornos da API da Tilary

### Resposta de Sucesso

```json
{
  "success": true,
  "status": 200,
  "message": "Operação realizada com sucesso",
  "data": {
    "id": 1,
    "phone": "85999998888",
    "price": "R$78,00",
    "email": "joao@email.com"
  },
  "timestamp": "2025-08-01T10:30:00Z"
}
```

### Resposta de Erro

```json
{
  "success": false,
  "status": 400,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Dados inválidos fornecidos"
  }
}
```

## Tratamento das Respostas

### Em caso de erro
O agente informa o passageiro e solicita a correção dos dados inválidos.

### Em caso de sucesso
O agente informa ao passageiro o valor da viagem e solicita confirmação.

#### Se o passageiro NÃO confirmar a viagem
O agente envia:

```json
{
  "id": 1,
  "status": "canceled"
}
```

#### Se o passageiro CONFIRMAR a viagem
O agente envia:

```json
{
  "id": 1,
  "status": "confirmed"
}
```

## Resumo do Fluxo

1. **Identificar intenção** do passageiro
2. **Solicitar origem e destino**
3. **Confirmar dados** coletados
4. **Corrigir informações**, se necessário
5. **Enviar payload** para Tilary
6. **Analisar retorno** (sucesso ou erro)
7. **Confirmar ou cancelar** viagem conforme resposta do passageiro