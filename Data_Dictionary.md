# Data Dictionary

## Dataset haqqında

Bu dataset müraciət məlumatlarını ehtiva edir. Dataset-də müraciətlərin identifikasiyası, yaradılma tarixi, statusu, score göstəricisi, proqram seçimi və yaş məlumatları təqdim olunur.

## Sütunların izahı

| Sütun adı | Məlumat tipi | İzah |
|-----------|--------------|------|
| application_id | Integer | Hər bir müraciət üçün unikal identifikasiya nömrəsi. |
| created_at | Date | Müraciətin yaradıldığı tarix. |
| status | String | Müraciətin cari vəziyyətini göstərir (ACCEPTED, PENDING, REJECTED). |
| score | Integer | Müraciət üçün verilmiş qiymətləndirmə balı. |
| program | String | Müraciətçinin seçdiyi proqram sahəsi. |
| age | Integer | Müraciətçinin yaşı. |


## KPI izahları

| KPI | İzah |
|---|---|
| Total Applications | Dataset-də mövcud olan ümumi müraciətlərin sayını göstərir. |
| Average Score | Bütün müraciətlərin orta bal göstəricisini göstərir. |
| Acceptance Rate | Qəbul edilmiş müraciətlərin ümumi müraciətlərə nisbətini faizlə göstərir. |
| Pending Rate | Gözləmədə olan müraciətlərin ümumi müraciətlərə nisbətini faizlə göstərir. |
| Rejection Rate | Rədd edilmiş müraciətlərin ümumi müraciətlərə nisbətini faizlə göstərir. |
| Highest Score | Dataset-də mövcud olan ən yüksək score dəyərini göstərir. |
| Lowest Score | Dataset-də mövcud olan ən aşağı score dəyərini göstərir. |
| Score Range | Ən yüksək və ən aşağı score arasındakı fərqi göstərir. |
| Missing Created Dates | created_at sütununda boş olan tarix məlumatlarının sayını göstərir. |
| Duplicate Applications | Təkrarlanan müraciət qeydlərinin sayını göstərir. |




## Data keyfiyyəti qeydləri

- `application_id` unikal identifikator kimi istifadə olunur.
- `created_at` sütununda bəzi boş dəyərlər mövcuddur.
- `status` kateqorik məlumatdır və üç əsas dəyərdən ibarətdir.
- `score` ədədi göstəricidir və analizlərdə istifadə olunur.
- Duplicate müraciət qeydə alınmamışdır.