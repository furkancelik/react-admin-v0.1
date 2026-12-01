# react-admin-v0.1

[English](README.md) · **Türkçe**

React yönetim panelimin ilk sürümü (2019): AdminLTE 3, Apollo Client hooks ve ürün / stok yönetimi.

> **Durum:** Arşivlendi. 2019 tarihli prototip; kayıt için duruyor, artık geliştirilmiyor.

İlk sürümü Temmuz 2019'da yazdım, giriş akışını Aralık 2019'da ekledim. [react-admin](https://github.com/furkancelik/react-admin)'in önceki hâli bu: dosya düzeni, `Initializing.js`'teki token kontrolü ve `me` sorgusunu çağıran oturum sarmalayıcısı neredeyse hiç değişmeden oraya geçti. Arayüz Türkçe.

Ekranlar ürünleri yönetiyor (ad, stok kodu, barkod, stok, fiyat, görseller). Arkasındaki GraphQL API GitHub'da yok.

## Özellikler
- Giriş: `login` mutation'ı bir JWT döndürüyor; token `localStorage`'da tutulup `authorization` başlığında gönderiliyor. Oturum sarmalayıcısı token'ı `me` sorgusuyla kontrol ediyor, kontrol başarısız olursa çıkış yapıyor.
- Ürünler: react-table ile liste (filtre, sayfalama, küçük görsel), ekleme, düzenleme, detay ve önbelleği iyimser (optimistic) güncelleyen silme.
- Görsel seçme penceresi: sunucudaki klasörlerde gezinme, birden çok dosya yükleme, klasör oluşturma ve dosya silme (`allFiles`, `fileUpload`, `newFolder`, `removeFiles`).
- CKEditor 4 ile zengin metin alanı.
- React bileşenlerine bölünmüş AdminLTE 3 arayüzü, Font Awesome 5 ikonları ve 404 sayfası.

## Kullanılan teknolojiler
- React 16.8 (hooks), react-scripts 3.0.1
- apollo-boost 0.4, react-apollo 2.5, react-apollo-hooks 0.5, graphql 14
- AdminLTE 3.0, Bootstrap 4.3, jQuery 3.4
- react-table 6, ckeditor4-react 1.0, axios 0.19, lodash, react-router-dom 5

## Proje yapısı
```text
src/
  index.js              # token başlıklı Apollo Client
  Initializing.js       # token'a göre giriş sayfasını ya da router'ı gösterir
  config.js             # API adresi, GET / POST / yükleme yardımcıları
  store/queries.js      # GraphQL belgeleri: ürünler, me, login
  pages/
    Product/            # data / create / edit / detail + ortak _form
    sessionWrapperHOC.js
  components/
    Layout/             # AdminLTE 3 header, sidebar, footer, card, giriş sayfası
    FileEditor/         # görsel seçici ve dosya tarayıcı penceresi
```

## Yerelde çalıştırma
```bash
yarn install
yarn start
```
Geliştirme ortamında uygulama `http://localhost:5000/graphql` ve `http://localhost:5000/file-upload` adreslerini çağırıyor (`src/config.js`); üretim adresi yer tutucu. API repoda yok.

> 2019'da React 16.8 ve Create React App 3 için yazıldı; güncel sürümlerde çalışması için büyük olasılıkla güncelleme gerekir.

## Mimari ailesi

2018-2020 arasında siteleri bir GraphQL API + React yönetim paneli mimarisi üzerine kurdum ve bu mimariyi sürekli geliştirdim. GitHub'a giren sürümler şunlar:

| Yıl | Repo | Rol | Öne çıkan teknoloji |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Yönetim paneli (CMS başlangıcı) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API başlangıç şablonu | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Yönetim paneli | AdminLTE 3, Apollo Client hooks, JWT ile giriş |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Deneme | MongoDB sürücüsü, DataLoader, N+1 sorgu sayımı |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, şema birleştirme |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, dosya yükleme |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Yönetim paneli | Apollo Client, React Bootstrap, dosya yöneticisi |

`react-admin-v0.1`, Apollo Client üzerine kurduğum ilk yönetim paneli ve `react-admin`'in doğrudan atası. Giriş sözleşmesi (`login(data: loginUserInput) { token }`, token'ın `authorization` başlığında öneksiz gönderilmesi) `graphql-boilerplate`'tekiyle aynı; ama yazıldığı ürün API'si bu ailede yok.
