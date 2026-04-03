# FedEx PSDU App

Backend Node.js + extensao Chrome para:

- registrar `uuid` e credenciais FedEx por usuario
- sincronizar drafts `READY_TO_FINALIZE` da tela de shipments
- enviar os drafts ao backend
- gerar links de `Etiqueta` e `Commercial Invoice`
- **✨ NOVO: Auto-sincronização a cada 30s**
- **✨ NOVO: Baixar PDFs localmente**
- **✨ NOVO: Gerenciar documentos salvos**
- **✨ NOVO: Melhorias em exclusão de envios**

## Estrutura

```text
src/
  extension/
    background.js
    content.js
    manifest.json
  server/
    clients/
    controllers/
    middlewares/
    routes/
    services/
    utils/
    server.js
  data/
    drafts/
    documents/        ✨ NOVO
    preferences/
```

## Scripts

```powershell
npm.cmd start
npm.cmd run dev
```

## Setup rapido

1. Copie `.env.example` para `.env`
2. Inicie o backend com `npm.cmd start`
3. Carregue `src/extension` em `chrome://extensions`
4. Abra a tela de shipments da FedEx
5. No painel da extensao:
   registre `UUID` e credenciais
   sincronize drafts
   processe e imprima `Etiqueta` ou `Commercial Invoice`

## Endpoints principais

### 📋 Drafts e Envios
- `POST /api/v1/drafts/save`
- `GET /api/v1/drafts`
- `GET /api/v1/drafts/:id`
- `GET /api/v1/drafts/:id/documents`
- `GET /api/v1/drafts/:id/documents/open`
- `POST /api/v1/drafts/:id/send-to-fedex`
- `DELETE /api/v1/drafts/:id`
- `GET /api/v1/generated-shipments`
- `DELETE /api/v1/generated-shipments/:trackingNumber` ✨ MELHORADO
- `POST /api/v1/generated-shipments/:trackingNumber/mark-printed`

### 📥 Documentos (NOVO)
- `POST /api/v1/documents/download` - Baixar PDF da FedEx
- `GET /api/v1/documents` - Listar PDFs salvos
- `GET /api/v1/documents/:filename` - Acessar PDF
- `DELETE /api/v1/documents/:filename` - Deletar PDF

### 📦 FedEx
- `POST /api/v1/fedex/shipments`
- `GET /api/v1/fedex/tracking/:trackingNumber`
- `PUT /api/v1/fedex/shipments/:shipmentId/cancel` - Tentar cancelar (NOVO)
- `POST /api/v1/fedex/documents/download` - Download direto (NOVO)
- `GET /api/v1/fedex/token-status`
- `DELETE /api/v1/fedex/token-cache`

### ⚙️ Configurações
- `GET /api/v1/users/:userId/fedex-settings`
- `PUT /api/v1/users/:userId/fedex-settings`
- `POST /api/v1/users/:userId/fedex-settings/select`
- `GET /api/v1/users/:userId/print-preferences`
- `PUT /api/v1/users/:userId/print-preferences`

## Últimas Alterações (v1.1)

### ✨ Novos Recursos
1. **Download de PDFs da FedEx** - Salva localmente em `data/documents/`
2. **Gerenciamento de Documentos** - Upload, listagem e deletar
3. **Fluxo de Sincronização** - Botão 🔄 para recarregar rastreamentos
4. **Melhor UX** - Select auto-atualiza após gerar/deletar envios

### 🔧 Melhorias Backend
1. Validação de PDF antes de salvar
2. Geração automática de filenames
3. Logs detalhados (✅ 🗑️ 📥)
4. Tratamento de erros da FedEx

### 📝 Documentação Nova
- [`FLUXO_DOCUMENTOS.md`](./FLUXO_DOCUMENTOS.md) - Guia completo de PDFs e cancelamentos
- [`exemplos-api.sh`](./exemplos-api.sh) - Exemplos cURL

## Nota

O projeto foi reduzido para o nucleo de runtime. Documentacao paralela, logs e scripts avulsos de teste foram removidos para facilitar o proximo refinamento.

## 🛍️ Integração Shopify

O sistema permite sincronizar o status de envio diretamente com a Shopify. Como os IDs provenientes de rascunhos da FedEx costumam ser UUIDs de middleware, utilizamos o `orderNumber` (ex: `#1027`) para localizar o pedido real.

### Fluxo de Fulfillment

1.  **Identificação**: Extração do `orderNumber` a partir do campo `sourceId` do rascunho.
2.  **Busca de Pedido**: Localização do ID numérico (int64) da Shopify via `GET /orders.json?name=#1027`.
3.  **Localização de Fulfillment**: Busca do `fulfillment_order_id` necessário para a API de 2023+ via `GET /orders/{order_id}/fulfillment_orders.json`.
4.  **Atualização**: Criação do fulfillment com o número de rastreio FedEx.

### Exemplo de Implementação (Lógica do Service)

```javascript
// Localizado em src/server/services/shopifyService.js
async function fulfillOrderWithTracking(draftPayload, trackingNumber) {
    const source = JSON.parse(draftPayload.sourceId);
    const orderNumber = source.orderNumber; // Ex: "#1027"

    // 1. Busca ID numérico real
    const orders = await shopify.get(`/orders.json?name=${encodeURIComponent(orderNumber)}`);
    const shopifyOrderId = orders.data.orders[0]?.id;

    // 2. Busca Fulfillment Order ID
    const fos = await shopify.get(`/orders/${shopifyOrderId}/fulfillment_orders.json`);
    const fulfillmentOrderId = fos.data.fulfillment_orders[0]?.id;

    // 3. Cria o Fulfillment
    return await shopify.post('/fulfillments.json', {
        fulfillment: {
            line_items_by_fulfillment_order: [{ fulfillment_order_id: fulfillmentOrderId }],
            tracking_info: {
                number: trackingNumber,
                company: "FedEx"
            },
            notify_customer: true
        }
    });
}
```

### ⚠️ Observações Importantes

-   **IDs Divergentes**: O ID no formato UUID (ex: `36b218ac...`) **não** é aceito pelos endpoints de `/orders` da Shopify. Sempre realize a busca pelo nome do pedido.
-   **Location ID**: Em lojas com múltiplos locais de estoque, o `fulfillment_order` já resolve automaticamente a prioridade de local, simplificando a requisição.
-   **Status**: Pedidos já finalizados ou cancelados retornarão erro `422 Unprocessable Entity` ao tentar criar um novo fulfillment.