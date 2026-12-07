# ChamaServ Mobile (Android)

App Android que empacota o `../frontend` com Capacitor. Não tem código de tela próprio:
o build do frontend é copiado para dentro do app.

## Testar localmente no Android Studio
1. Backend: `cd ../backend && docker compose up -d && CORS_LIBERAR_TUDO=true ./mvnw spring-boot:run`
2. `npm run sync:local` (build do frontend apontando para `10.0.2.2:8000`, o PC visto pelo emulador)
3. `npm run open` → no Android Studio, escolha um dispositivo e clique em Run.

Celular físico: use `VITE_API_URL=http://<IP-do-PC>:8000/api/v1 npm run sync` (mesma rede Wi‑Fi).
Depois de mudar o frontend, rode o sync de novo.
