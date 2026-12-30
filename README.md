# موقع عيادة دكتور محمد عبد الباسط الوالي

## 1) حطي بيانات العيادة
افتحي `index.html` وفي أول الملف هتلاقي `CONFIG`:
- `whatsapp`: رقم الواتساب بالصيغة الدولية من غير + (مثال للصيغة: 2010xxxxxxxx)
- `phone`: رقم الاتصال
- `address`: العنوان
- `mapsUrl`: رابط المكان من Google Maps (مشاركة > نسخ الرابط)
- `mapEmbed`: (اختياري) رابط الخريطة المدمجة (مشاركة > تضمين خريطة > الرابط اللي جوه src)
- `hours`: المواعيد

## 2) انشري الموقع مجاناً على GitHub Pages
```bash
cd clinic-site
git init
git add .
git commit -m "Clinic website"
git branch -M main
git remote add origin https://github.com/USERNAME/clinic-site.git
git push -u origin main
```
بعدها في GitHub: Settings > Pages > Source: Deploy from a branch > main / root > Save.
الرابط هيبقى: `https://USERNAME.github.io/clinic-site/`

بعد ما تعرفي الرابط، غيّري `YOUR-SITE-LINK` في `index.html` و`robots.txt` و`sitemap.xml` للرابط ده.

## 3) أي تعديل بعد كده
```bash
git add .
git commit -m "Update clinic info"
git push
```

## 4) الظهور في جوجل
- Google Search Console: ضيفي الموقع (URL prefix)، أكدي الملكية، وابعتي `sitemap.xml`، واطلبي فهرسة الصفحة الرئيسية.
- Google Business Profile (business.google.com): اعملي ملف للعيادة وحطي فيه لينك الموقع ورقم الواتساب. ده اللي بيخلي العيادة تظهر على الخريطة ولما حد يدور على "دكتور أطفال" قريب منه.
