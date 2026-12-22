# 📊 Power BI Sales Dashboard

## Layihə haqqında

Bu layihədə satış məlumatlarının analizi üçün interaktiv Power BI dashboard hazırlanmışdır. Dashboard-un məqsədi satış performansını müxtəlif aspektlərdən təhlil etmək, əsas biznes göstəricilərini vizuallaşdırmaq və qərarvermə prosesini dəstəkləməkdir.

## Məlumat modeli

Layihədə 7 ayrı CSV faylı Power BI-a import edilmişdir. Data keyfiyyəti yoxlanılmış, sütunların data type-ları Power Query vasitəsilə düzəldilmiş və məlumat modeli **Star Schema** prinsiplərinə uyğun qurulmuşdur.

Məlumat modelinin etibarlılığını təmin etmək üçün:

- Data type-lar yoxlanılmış və düzəldilmişdir.
- Null və Error dəyərləri analiz edilmişdir.
- Primary Key-lərin unikallığı yoxlanılmışdır.
- Referential Integrity **Left Anti Join** vasitəsilə təsdiqlənmişdir.
- Relationship-lər **One-to-Many**, **Single Direction** və **Active** şəkildə qurulmuşdur.

---

## Dashboard vizualları

Dashboard aşağıdakı biznes suallarına cavab vermək üçün hazırlanmışdır:

- 📈 Satış trendinin zaman üzrə analizi (Line Chart)
- 📦 Məhsul kateqoriyaları üzrə ümumi satışlar
- 🌍 Ölkələr üzrə satış performansı
- 👨‍💼 Ən yüksək satış edən Top 10 əməkdaş
- 🍩 Satışların kanallar üzrə bölgüsü
- 💰 Məhsul kateqoriyaları üzrə ümumi mənfəət

Əlavə olaraq istifadəçi təcrübəsini artırmaq məqsədilə:

- Bookmark funksiyası
- Map Tooltip
- Dynamic KPI kartları

istifadə edilmişdir. 
**FactSalesTarget** cədvəli modelə import edilib, lakin digər cədvəllərlə relationship qurulmayıb və dashboard hesablamalarında istifadə olunmayıb.

---

## İnteraktivlik

Dashboard istifadəçilərin məlumatları müxtəlif istiqamətlərdən analiz edə bilməsi üçün aşağıdakı slicerlərlə hazırlanmışdır:

- Year
- Country (Dropdown + Search)
- Category
- Channel

Bütün slicerlər dashboard üzərindəki vizuallarla qarşılıqlı əlaqədə işləyir və seçilən filtrə uyğun olaraq bütün göstəricilər avtomatik yenilənir.

---

## KPI göstəriciləri

Dashboard-da aşağıdakı əsas KPI-lar hazırlanmışdır:

- Total Sales
- Previous Year Sales
- Sales Growth
- Sales Growth %

Əvvəlki ilin satış göstəricilərinin hesablanması üçün **Time Intelligence** funksiyalarından istifadə olunmuş və **DimDate2** cədvəli **Mark as Date Table** kimi təyin edilmişdir.
> **Qeyd:** İllik müqayisə üçün Year slicer-də bir il seçilməlidir (məsələn, 2024: artım təxminən 1,39%). Bütün illər seçildikdə Sales Growth % illik artım kimi şərh edilməməlidir.

---

## İstifadə olunan DAX measure-lər

```DAX
Total Sales =
SUM(FactSales[SalesAmount])
```

```DAX
Total Profit =
SUM(FactSales[Profit])
```

```DAX
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DimDate2[Date])
)
```

```DAX
Sales Growth =
[Total Sales] - [Previous Year Sales]
```

```DAX
Sales Growth % =
DIVIDE(
    [Sales Growth],
    [Previous Year Sales],
    0
)
```

---

## Dashboard dizaynı

Dashboard hazırlanarkən aşağıdakı prinsiplərə əməl edilmişdir:

- Aydın vizual iyerarxiya
- Ardıcıl rəng sxemi
- Sadə və oxunaqlı dizayn
- KPI kartlarının ön planda yerləşdirilməsi
- View → Theme Gallery bölməsindən hazır mövzunun tətbiqi
- Bookmark və Tooltip vasitəsilə interaktivliyin artırılması

---

## İstifadə olunan texnologiyalar

- Microsoft Power BI
- Power Query
- DAX
- Star Schema
- Power BI Bookmarks
- Tooltip Pages
- Interactive Slicers

## Əsas nəticələr

- İllik satışlar sabitdir: ən yüksək 2019 (10,19M), ən aşağı 2023 (10,02M).
- Satışda lider Clothing (14,4M), mənfəətdə isə Accessories (5,1M) kateqoriyasıdır.
- Satışlar 4 kanal arasında demək olar bərabər bölünüb (hər biri ~25%).
- Ən yüksək nəticəli 5 əməkdaşın hər biri 2,8M-dən çox satış edib.

### Sales Analysis
![Sales Analysis](screenshots/dashboard-sales-analysis.png)
