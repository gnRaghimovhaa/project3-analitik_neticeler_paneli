# Data Analytics Dashboard Layihəsi

## Layihənin məqsədi

Bu layihənin məqsədi təcrübə proqramına müraciət edən namizədlərin məlumatlarını analiz etmək və əsas göstəriciləri (KPI-ləri) dashboard vasitəsilə vizuallaşdırmaqdır.

Dashboard vasitəsilə müraciətlərin ümumi sayı, orta bal göstəricisi, qəbul və rədd olunma faizləri, proqram bölgüsü və məlumat keyfiyyəti göstəriciləri analiz edilmişdir.

# Dashboard-da göstərilən göstəricilər

- Ümumi müraciət sayı (Total Applications)
- Orta bal göstəricisi (Average Score)
- Qəbul olunma faizi (Acceptance Rate)
- Rədd olunma faizi (Rejection Rate)
- Gözləmədə olan müraciət faizi (Pending Rate)
- Status üzrə müraciət bölgüsü
- Proqramlar üzrə müraciət bölgüsü
- Data keyfiyyəti göstəriciləri

# İstifadə olunan alətlər

- Google Sheets
- Data Visualization
- GitHub
- Visual Studio Code

## Analiz addımları

- Dataset analiz üçün yoxlanıldı və KPI hesablamaları üçün hazırlandı.
- Ümumi müraciət sayı və orta bal göstəricisi hesablandı.
- Status məlumatlarına əsasən qəbul edilən, gözləmədə olan və rədd edilən müraciətlərin sayı müəyyən edildi.
- Proqramlar üzrə müraciət bölgüsü analiz edildi.
- Məlumat keyfiyyətini qiymətləndirmək üçün boş tarixlər və duplicate məlumatlar yoxlanıldı.
- Dashboard üzərində əsas göstəricilər və qrafiklər yaradıldı.


## Layihə strukturu

```text
task-3/
│
├── Dashboard.xlsx
├── Data_Dictionary.md
├── README.md
│
├── data/
│   └── clean_task6.csv
│
├── reports/
    ├── summary.md
    ├── problem_statements.md
    ├── reflection.md
    └── test_results.md
│
└── screenshots/
    ├── kpi_dashboard.png
    ├── status_distribution.png
    ├── program_distribution.png
    └── data_quality.png

```


## Dashboard görüntüləri

### KPI Summary

![KPI Dashboard](screenshots/kpi_dashboard.png)

### Application Status Distribution

![Status Distribution](screenshots/status_distribution.png)

### Applications by Program

![Program Distribution](screenshots/program_distribution.png)

### Data Quality

![Data Quality](screenshots/data_quality.png)



## Nəticə

Dashboard hazırlanaraq müraciət məlumatları üzrə əsas analitik göstəricilər əldə edildi.

Ümumilikdə 100 müraciət analiz edildi, orta bal göstəricisi 76.53 olaraq hesablandı və müraciətlərin status və proqramlara görə bölgüsü vizuallaşdırıldı.

Hazırlanmış dashboard məlumatların daha rahat izlənilməsinə və əsas göstəricilər əsasında qərarların dəstəklənməsinə imkan yaradır.



## Öyrənilənlər və məhdudiyyətlər

Bu layihə zamanı KPI hesablanması, məlumatların vizuallaşdırılması və dashboard hazırlanması praktiki olaraq tətbiq edildi.

Həmçinin məlumat keyfiyyətinin yoxlanılması, analitik nəticələrin təqdim edilməsi və dashboard vasitəsilə məlumatların daha aydın göstərilməsi öyrənildi.

Dataset sintetik olduğu üçün nəticələr real müraciət məlumatlarını tam şəkildə əks etdirməyə bilər.