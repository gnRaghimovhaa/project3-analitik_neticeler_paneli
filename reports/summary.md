# Layihə Xülasəsi

## Layihə haqqında

Bu layihə Talora Data Analytics Internship proqramı çərçivəsində hazırlanmışdır. Layihədə müraciət məlumatları analiz edilmiş, əsas biznes göstəriciləri (KPI) hesablanmış və nəticələrin daha rahat izlənilməsi üçün dashboard hazırlanmışdır.

Analiz zamanı müraciətlərin ümumi sayı, status bölgüsü, score göstəriciləri və proqramlara görə paylanma araşdırılmışdır.

---

## İstifadə olunan məlumat

Əsas məlumat faylı:

- `clean_task3.csv`

İstifadə olunan sütunlar:

- `application_id`
- `created_at`
- `status`
- `score`
- `program`
- `age`

Məlumat dəsti 100 sintetik müraciətdən ibarətdir.

---

## Hesablanan KPI nəticələri

| KPI | Nəticə |
|---|---|
| Ümumi müraciət sayı | 100 |
| Orta score | 76.53 |
| Acceptance Rate | 34.00% |
| Pending Rate | 30.00% |
| Rejection Rate | 36.00% |
| Ən yüksək score | 100 |
| Ən aşağı score | 51 |
| Score Range | 49 |
| Boş created_at sayı | 10 |
| Duplicate müraciət sayı | 0 |

---

## Status analizi

| Status | Say | Faiz |
|---|---|---|
| ACCEPTED | 34 | 34.00% |
| PENDING | 30 | 30.00% |
| REJECTED | 36 | 36.00% |

---

## Proqram analizi

| Proqram | Say | Faiz |
|---|---|---|
| Data Analytics | 24 | 24.00% |
| Backend | 23 | 23.00% |
| Frontend | 26 | 26.00% |
| AI Automation | 27 | 27.00% |

---

## Data keyfiyyəti yoxlamaları

Layihə çərçivəsində məlumatların keyfiyyətini yoxlamaq üçün aşağıdakı analizlər aparılmışdır:

- Boş dəyərlərin yoxlanılması
- Duplicate qeydlərin yoxlanılması
- KPI nəticələrinin yoxlanılması
- Dashboard göstəricilərinin təsdiqlənməsi

Nəticə olaraq:

- `created_at` sütununda 10 boş dəyər müəyyən edilmişdir.
- Duplicate müraciət aşkar edilməmişdir.
- Hesablanan KPI nəticələri dashboard-da uğurla təqdim edilmişdir.

---

## Nəticə

Bu layihə məlumatların analizi, KPI hesablanması və dashboard vasitəsilə vizuallaşdırılması mərhələlərini nümayiş etdirir.

Hazırlanmış dashboard müraciət prosesinin əsas göstəricilərini izləməyə, proqramlar üzrə bölgünü analiz etməyə və məlumat əsaslı qərarverməni dəstəkləməyə imkan verir.
