# TaskFlow API — КП 2-16
Worker з КП 2-15 з незмінним умовним UPDATE та HTTP 200/409/404. Для КП 2-16 використовується окрема локальна D1, попередній хмарний реліз КП 2-15 не змінюється.

У сусідньому каталозі client: npm ci, npm run build.
У server: npm ci, npx wrangler d1 migrations apply DB --local, npm run local.
Застосунок доступний на http://127.0.0.1:8787.
Клієнт: https://github.com/KomanDUREX/KP_2_16/tree/practical-13-conflicts
