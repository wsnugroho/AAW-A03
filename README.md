# AAW A03 - SuiLens

Deployment microservice SuiLens untuk Assignment A03:

- dokumentasi OpenAPI pada setiap backend service
- alur notifikasi real-time berbasis WebSocket
- deployment Kubernetes pada namespace `suilens-2306275084`

## Endpoint Aplikasi

- Frontend: `http://192.168.18.242`
- Catalog Service Swagger: `http://192.168.18.241:3001/swagger`
- Order Service Swagger: `http://192.168.18.244:3002/swagger`
- Notification Service Swagger: `http://192.168.18.243:3003/swagger`

## Dokumentasi OpenAPI

### Catalog Service

- URL: `http://192.168.18.241:3001/swagger`

![Catalog Health](assets/lense-health.png)
![Catalog List All Lenses](assets/lense-list-all.png)
![Catalog Get Lens By ID](assets/lense-get-by-id.png)

### Order Service

- URL: `http://192.168.18.244:3002/swagger`

![Order Health](assets/order-health.png)
![Order List All Orders](assets/order-list-all.png)
![Order Create](assets/order-create.png)
![Order Get By ID](assets/order-get-by-id.png)

### Notification Service

- URL: `http://192.168.18.243:3003/swagger`

![Notification Health](assets/notification-health.png)

## Deployment Kubernetes

- Namespace: `suilens-2306275084`


```bash
kubectl get pods -o wide -n suilens-2306275084
```

![kubectl get pods -o wide](assets/kubectl-pods-suilens.png)

## Smoke Test

Smoke test dijalankan terhadap endpoint Kubernetes yang sudah diekspos melalui MetalLB.

```bash
curl http://192.168.18.241:3001/api/lenses | jq
LENS_ID=$(curl -s http://192.168.18.241:3001/api/lenses | jq -r '.[0].id')

curl -X POST http://192.168.18.244:3002/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerName": "Wisnu Nugroho",
    "customerEmail": "2306275084@gmail.com",
    "lensId": "'"$LENS_ID"'",
    "startDate": "2025-03-01",
    "endDate": "2025-03-05"
  }' | jq
```

Hasil yang diamati:

- endpoint Catalog mengembalikan 3 data lensa hasil seed
- endpoint Order berhasil membuat order
- Notification service menerima event `order.placed`
- Notification service berhasil mencatat notifikasi untuk order tersebut

## Notifikasi Real-Time

- Notification WebSocket: `ws://192.168.18.243:3003/ws/notifications`

### Sebelum POST /api/orders

![Live Notification Before](assets/live-notification-before.png)

### Setelah POST /api/orders

![Live Notification After](assets/live-notification-after.png)
