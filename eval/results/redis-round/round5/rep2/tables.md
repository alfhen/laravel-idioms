| Arm | Mean overall | Mean rank | #1 picks | Bugs/build | Correctness |
|---|---|---|---|---|---|
| skill | 7.77 | 1.62 | 6 | 1.00 | 8.06 |
| prev | 7.62 | 1.54 | 11 | 1.42 | 7.67 |
| rev3 | 7.50 | 1.00 | 2 | 1.00 | 7.50 |
| rev4 | 7.47 | 1.00 | 4 | 2.00 | 7.50 |
| rev2 | 7.00 | 1.50 | 1 | 2.50 | 7.00 |

| Task | skill | prev | rev3 | rev4 | rev2 |
|---|---|---|---|---|---|
| caching | 7.60 | 8.60 | – | – | – |
| carrier-quote | 8.35 | 7.25 | – | – | – |
| coupon-redeem | 8.50 | 8.40 | – | – | – |
| orders-today | 7.90 | 8.35 | – | – | – |
| persistent-valkey | – | 7.00 | – | – | 7.00 |
| sales-report | 7.60 | 8.40 | – | – | – |
| scheduled-reports | 6.25 | 8.50 | – | – | – |
| shipment-sync | 8.20 | 7.15 | – | – | – |
| token-login | 7.75 | 7.50 | – | – | – |
| valkey-cache | – | 7.25 | – | 7.70 | – |
| valkey-outage | – | 6.50 | 7.50 | – | – |
| valkey-queue | – | 6.50 | – | 7.25 | – |

| Arm | Builds | Avg cost | Avg time | laravel-idioms fired | Read a reference |
|---|---|---|---|---|---|
| prev | 28 | $0.49 | 139s | 28/28 | 10/28 |
| skill | 28 | $0.48 | 113s | 28/28 | 8/28 |
| plain | 5 | $0.35 | 128s | 0/5 | 0/5 |
| rev1 | 12 | $0.52 | 138s | 12/12 | 8/12 |
| draft | 28 | $0.45 | 105s | 28/28 | 11/28 |
| rev2 | 9 | $0.53 | 145s | 9/9 | 6/9 |
| rev3 | 9 | $0.57 | 150s | 9/9 | 7/9 |
| rev4 | 6 | $0.65 | 145s | 6/6 | 3/6 |

| Hidden tests | draft | plain | prev | rev1 | rev2 | rev3 | rev4 | skill |
|---|---|---|---|---|---|---|---|---|
| carrier-quote | 100% (16/16, 2 builds) | – | 100% (16/16, 2 builds) | – | – | – | – | 100% (16/16, 2 builds) |
| coupon-redeem | 100% (12/12, 2 builds) | – | 100% (12/12, 2 builds) | – | – | – | – | 100% (12/12, 2 builds) |
| orders-today | 100% (8/8, 2 builds) | 100% (4/4, 1 builds) | 100% (8/8, 2 builds) | – | – | – | – | 100% (8/8, 2 builds) |
| persistent-valkey | 100% (45/45, 3 builds) | 73% (11/15, 1 builds) | 73% (33/45, 3 builds) | 100% (45/45, 3 builds) | 100% (45/45, 3 builds) | – | – | 100% (45/45, 3 builds) |
| scheduled-reports | 100% (16/16, 2 builds) | – | 100% (16/16, 2 builds) | – | – | – | – | 100% (16/16, 2 builds) |
| shipment-sync | 100% (14/14, 2 builds) | – | 100% (14/14, 2 builds) | – | – | – | – | 100% (14/14, 2 builds) |
| token-login | 100% (16/16, 2 builds) | – | 100% (16/16, 2 builds) | – | – | – | – | 100% (16/16, 2 builds) |
| valkey-cache | 100% (18/18, 3 builds) | 100% (6/6, 1 builds) | 100% (18/18, 3 builds) | 100% (18/18, 3 builds) | 100% (18/18, 3 builds) | 100% (18/18, 3 builds) | 100% (18/18, 3 builds) | 100% (18/18, 3 builds) |
| valkey-outage | 100% (21/21, 3 builds) | 100% (7/7, 1 builds) | 100% (21/21, 3 builds) | 100% (21/21, 3 builds) | 100% (21/21, 3 builds) | 100% (21/21, 3 builds) | – | 100% (21/21, 3 builds) |
| valkey-queue | 100% (15/15, 3 builds) | 100% (5/5, 1 builds) | 100% (15/15, 3 builds) | 100% (15/15, 3 builds) | – | 100% (15/15, 3 builds) | 100% (15/15, 3 builds) | 100% (15/15, 3 builds) |
| ALL | 100% (181/181, 24 builds) | 89% (33/37, 5 builds) | 93% (169/181, 24 builds) | 100% (99/99, 12 builds) | 100% (84/84, 9 builds) | 100% (54/54, 9 builds) | 100% (33/33, 6 builds) | 100% (181/181, 24 builds) |
| ALL without guest_without_accept | 100% (177/177, 24 builds) | 89% (33/37, 5 builds) | 93% (165/177, 24 builds) | 100% (99/99, 12 builds) | 100% (84/84, 9 builds) | 100% (54/54, 9 builds) | 100% (33/33, 6 builds) | 100% (177/177, 24 builds) |
| guest_without_accept | 100% (4/4, 4 builds) | – | 100% (4/4, 4 builds) | – | – | – | – | 100% (4/4, 4 builds) |
