---
layout: post
title: "Laravel for Rust ile Okurun Seyir Defteri"
date: 2026-12-19 06:00:00
tags:
    - rust
    - laravel
    - laravel-rust
    - axum
    - tokio
    - inertia
    - react
    - orm
    - web-development
    - integration-testing
categories:
    - Programlama Dilleri
---
Her şey her şeyin **Rust** ile yeniden yazılmaya başlaması ile başladı :) Bu sefer sıra **PHP** dünyasının en sevilen framework'lerinden **Laravel**'e geldi. Laravel ekibi, framework'ün kültürünü ve geliştirici ergonomisini Rust'a taşıyan **Laravel for Rust** isimli bir çalışma yayınladı. Bu satırları yazarken proje henüz beta aşamasında ve hatta bir de [Go sürümü](https://laravel.com/blog/introducing-laravel-for-go) duyurulmuş durumda. Uzun zamandır web tarafında Rust ile bir şeyler denemek istiyordum. Bu fırsatı kaçırmayıp **Okurun Seyir Defteri** adını verdiğim küçük bir uygulama geliştirdim. Kısaca satır aralarını çizdiğim kitapları ve onlardan aldığım alıntıları yönettiğim basit bir uygulama. Büyük ihtimalle gerçek hayatta kullanmayacağım ama Laravel for Rust'ın dikkat çekici özelliklerini görmek için iyi bir bahane oldu. Bu yazıda adım adım ilerleyerek hem kendime hem de sizlere hatırlatıcı notlar çıkarmaya çalışacağım. Öyleyse vakit kaybetmeden başlayalım.

## Laravel for Rust Nedir?

Çalışma iki ayrı repo üzerinden yürüyor. Şablon uygulama [laravel/rust](https://github.com/laravel/rust) reposunda, framework çekirdeği ise [laravel/rust-framework](https://github.com/laravel/rust-framework) reposunda yer alıyor. Dolayısıyla oluşturacağımız uygulamanın `Cargo.toml` dosyasında `laravel-rust` küfesine *(crate)* bir bağımlılık bulunuyor. Altyapıda **Axum** ve **Tokio** küfeleri kullanılıyor. Laravel bunların üzerine PHP tarafından alışkın olduğumuz ergonomiyi ekliyor. Öne çıkan yanlarını kısaca şöyle özetleyebilirim.

- Rust'ın katı derleme ve bellek güvenliği kuralları elbette burada da geçerli. Pek çok hata çalışma zamanına kalmadan derleyici tarafından yakalanıyor.
- `#[model]` makrosu ile işaretlenmiş düz bir struct, bir ORM modeli haline gelebiliyor. Sütunlar tipli olduğu için sorgularda yapılan hatalar derleme zamanında ortaya çıkıyor.
- Doğrulama *(validation)* bir tip olarak tanımlanıyor. Üstelik formu kimin gönderebileceğini söylemek zorunlu. Bu beyan yoksa kod derlenmiyor.
- Route'lara string isimlerle değil handler fonksiyonları ile bağlanılıyor.
- Takvime yayılan işleri yürüten kalıcı *(durable)* workflow'lar, kuyruklar *(queues)* ve zamanlanmış görevler gibi birçok yetenek hazır geliyor.

Tabii projenin bir diğer öne çıkan detayı da yapay zeka ajanları ile geliştirilmeye uygun tasarlanmış olması. Şablonla birlikte `AGENTS.md`, `CLAUDE.md` ve `.agents/skills` altında hazır yetenek *(skill)* dokümanları geliyor.

## Kurulum ve Yürüyen İskelet

Adettendir, işe yürüyen bir iskelet *(Walking Skeleton)* ile başlamakta yarar var. Ben **Windows 11** tabanlı bir sistemde çalıştım. Ortamımda **Rust**, **Node.js** ve **Git** kurulu durumdaydı. İlk iş **Laravel CLI**'ı yüklemek. PowerShell üzerinden aşağıdaki komutları çalıştırmak yeterli.

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
irm https://laravel.com/install.ps1 | iex
```

> `-Scope Process` ayarı sadece açık olan terminal penceresi için geçerlidir. Pencereyi kapattığınızda sistemin çalıştırma politikası olduğu gibi kalır.

CLI yüklendikten sonra yeni bir proje oluşturabiliriz.

```bash
laravel new hello-world --rust
```

![Laravel Rust 00](/assets/images/2026/LaravelRust_00.png)

Bu komut `.env` dosyasını ve uygulama anahtarını *(APP_KEY)* üretiyor, npm paketlerini kuruyor ve projeyi ilk kez derliyor. Hazır gelen önyüz **Inertia**, **React**, **TypeScript**, **Tailwind** ve **Vite Plus** üzerine kurulu.

Laravel ilk kurulumda **PostgreSQL** kullanacak şekilde ayarlanıyor. Ben öğrenme aşamasında daha hafif olan **SQLite** ile ilerlemeyi tercih ettim. Bunun için iki yerde değişiklik yapmak gerekiyor. Birincisi `Cargo.toml` dosyasındaki veritabanı özelliği *(feature)*.

```toml
[dependencies]
laravel-rust = { version = "0.2", features = ["database-sqlite", "redis", "sqs"] }
```

İkincisi ise `.env` dosyasındaki bağlantı bilgileri.

```env
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
```

Sondaki `?mode=rwc` parametresi veritabanı dosyası yoksa ilk bağlantıda oluşturulmasını sağlıyor. Artık migration planını çalıştırabiliriz.

```bash
laravel migrate
```

![Laravel Rust 01](/assets/images/2026/LaravelRust_01.png)

Bu komut users, sessions, cache ve jobs gibi tabloları otomatik olarak oluşturuyor. Laravel özünde bir web uygulaması için gereken birçok işlevi *(scheduler, auth, queue, cache vb.)* barındırdığından bunlarla ilgili tablolar da hazır geliyor. Uygulamayı geliştirme modunda başlatmak için ise tek bir komut yeterli.

```bash
laravel dev
```

Bu komut sunucuyu, kuyruk işçisini *(queue worker)* ve Vite'ı birlikte ayağa kaldırıyor. Uygulama `http://127.0.0.1:8000` adresinden erişilebilir hale geliyor. Önce ana sayfadaki etkileyici ascii şovunu izleyelim.

![Laravel Rust 02](/assets/images/2026/LaravelRust_02.png)

`/up` adresi ile sağlık kontrolü *(health check)* yapabiliriz.

![Laravel Rust 03](/assets/images/2026/LaravelRust_03.png)

`/api/version` adresi ise uygulamanın sürüm bilgisini JSON formatında döndürüyor.

![Laravel Rust 04](/assets/images/2026/LaravelRust_04.png)

Ayrı bir terminalden route listesine de bakmakta yarar var.

```bash
laravel route:list
```

![Laravel Rust 05](/assets/images/2026/LaravelRust_05.png)

Proje yapısında dikkatimi çeken birkaç nokta oldu. `src/main.rs` dosyası tek satırdan ibaret ve uygulamayı `app::configure().run()` ile başlatıyor. Asıl kalp `src/app.rs` dosyasında atıyor. Migration'lar, kimlik doğrulama, route dosyaları ve middleware'ler burada tek bir builder zinciri ile kaydediliyor. Bir de proje adı ne olursa olsun kütüphane adı `app` olarak kalıyor. Bu yüzden testlerde import'lar `use app::...` ile başlıyor.

## Milyon Dolarlık Hata

Şaka şaka... O kadar değil. Günümüz aceleciliği ile yukarıdaki değişikliklerden sonra kodları hemen GitHub'a gönderdim. Proje şablonu hazır bir CI hattı ile birlikte geliyor *(`.github/workflows/ci.yml`)*. Ancak hat ilk adımda kırmızı yandı.

![Laravel Rust 06](/assets/images/2026/LaravelRust_06.png)

Sebebi, `Cargo.toml` dosyasında yalnızca `database-sqlite` özelliğini açmış olmamdı. CI hattı testleri bir PostgreSQL servisine karşı çalıştırıyor *(YAML dosyasında `DATABASE_URL: postgres://...` tanımlı)* ama derlenen uygulamanın içinde PostgreSQL sürücüsü yoktu. Laravel for Rust'ta veritabanı sürücüsü Cargo feature'ı ile **derleme zamanında** seçiliyor. Bu nedenle bağlantı adresindeki şemanın *(`sqlite:` ya da `postgres://`)* derlenmiş sürücü ile uyuşması gerekiyor. Çözüm olarak iki sürücüyü birlikte açtım. Framework hangi sürücüyü kullanacağını bağlantı adresinden anlıyor. Böylece yerelde SQLite ile geliştirmeye devam ederken CI'daki YAML dosyasına hiç dokunmadan PostgreSQL ile test edebiliyoruz.

```toml
[dependencies]
laravel-rust = { version = "0.2", features = ["database-postgres", "database-sqlite", "redis", "sqs"] }
```

İşin ilginç yanı yerel testlerde de bir sürprizle karşılaştım. SQLite ile `cargo test` çalıştırdığımda testler `BUG: generated un-parseable URL: InvalidPort` hatası ile patladı. Framework kodunu biraz kurcalayınca sebebi ortaya çıktı. 0.2.0 sürümü, test veritabanının dosya yolunu sqlx ile bir URL'ye çevirirken mutlak yolu `sqlite://` öneki ile birleştiriyor. Windows'ta sonuç `sqlite://C:\Users\...` gibi bir şey oluyor ve URL ayrıştırıcı `C:` kısmını sunucu ve port sanıyor. Linux'ta yollar `/` ile başladığı için bu sorun yaşanmıyor. Framework'ün ana dalında sqlx yerine rusqlite'a geçildiği için bir sonraki sürümde düzelmesi bekleniyor. O zamana kadar testleri yerelde de **Docker** üzerinde koşan bir PostgreSQL ile çalıştırmaya karar verdim *(Yoksa PostgreSQL'e doğru mu gidiyoruz?)*

```bash
# 5432 portunu kullanan başka bir container olduğu için 5435'i kullandım
docker run --name seyir-pg -e POSTGRES_PASSWORD=password -e POSTGRES_DB=laravel -p 5435:5432 -d postgres:18-alpine

# Developer Command Prompt (cmd) üzerinde
set DATABASE_URL=postgres://postgres:password@127.0.0.1:5435/laravel
cargo test
set DATABASE_URL=
```

Terminalde tanımlanan ortam değişkeni `.env` dosyasındaki değeri ezdiği için `.env` dosyasına dokunmaya gerek kalmıyor. Son satır ise değişkeni temizleyerek `laravel dev` komutunun tekrar SQLite'a dönmesini sağlıyor.

![Laravel Rust 07](/assets/images/2026/LaravelRust_07.png)

> Bu süreçte öğrendiğim bir diğer önemli şey de framework dokümantasyonunun crate'in içinde dağıtılması. İnternette okuduğunuz doküman ile projenizdeki sürüm farklı olabilir. Ben de ilk migration'ı yazarken ana daldaki dokümana bakıp `Transaction` tipini kullandım ve derleme hatası aldım. 0.2.0 sürümünde bu tipin adı `AnyTransaction`. Şablondaki `AGENTS.md` dosyası da yapay zeka ajanlarına tam olarak bunu söylüyor: API'yi tahmin etme, kurulu sürümün dokümanını oku.

## İlk Tablo ve Model

Uygulamanın ilk kaynağı kitaplar. Önce bir migration dosyası oluşturalım.

```bash
laravel make:migration create_books_table
```

Komut, adındaki `create_..._table` kalıbından tablo adını çıkarıyor ve `database/migrations` klasöründe zaman damgalı bir dosya oluşturuyor *(`2026_12_08_200134_create_books_table.rs` gibi)*. Dosya `id` ve `timestamps` sütunları hazır olarak geliyor. Bize kalan aradaki sütunları eklemek. Pek tabii bu bir Rust dosyası.

```rust
use laravel::db::AnyTransaction;

pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("books", |table| {
            table.id();
            table.string("title");
            table.string("author");
            table.date("discussed_on");
            table.text("notes").nullable();
            table.timestamps();
        })
        .await
}
```

Migration'lar `migrations!` makrosu ile binary'nin içine derleniyor ve sadece ileri gidiyor. Yani bir `down` fonksiyonu yok. Bir değişikliği geri almak gerekirse yeni bir migration yazılıyor. Planı çalıştırıp durumuna bakalım.

```bash
laravel migrate
laravel migrate:status
```

![Laravel Rust 08](/assets/images/2026/LaravelRust_08.png)

Sırada tabloya karşılık gelen model var. Framework'te `make:model` gibi bir komut bulunmuyor. Şu an tek kod üreteci `make:migration`. Modeli `src/models/book.rs` dosyasına elle yazıyoruz.

```rust
use laravel::model::model;
use laravel::time::{Timestamp, civil::Date};

#[model]
pub struct Book {
    pub id: i64,
    pub title: String,
    pub author: String,
    pub discussed_on: Date,
    pub notes: Option<String>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}
```

Rust'ın modül yapısı gereği bunu `src/models/mod.rs` dosyasına eklemeyi de unutmamak gerekiyor.

```rust
mod book;
mod user;

pub use book::Book;
pub use user::{User, UserFactory};
```

Tablo adı struct adından türetiliyor *(Book -> books)*. SQL tarafındaki `date` sütunu Rust'ta `civil::Date` ile, NULL olabilen sütunlar ise `Option<T>` ile karşılanıyor. `#[model]` makrosu serileştirme işini de kendisi üstlendiği için modeli doğrudan React tarafına prop olarak gönderebiliyoruz.

## Tohumları Ekelim (Seeder)

Henüz bir kayıt formumuz olmadığından tabloya örnek verileri bir seeder ile ekleyelim. `database/seeders/books.rs` dosyasını aşağıdaki gibi yazabiliriz.

```rust
use laravel::db::seeder;
use laravel::model::create;
use laravel::time::civil;

use crate::models::Book;

#[seeder]
pub async fn books() -> laravel::Result<()> {
    create!([
        Book {
            title: "Tutunamayanlar",
            author: "Oğuz Atay",
            discussed_on: civil::date(2026, 9, 12)
        },
        Book {
            title: "Kürk Mantolu Madonna",
            author: "Sabahattin Ali",
            discussed_on: civil::date(2026, 10, 10)
        },
        Book {
            title: "İnce Memed",
            author: "Yaşar Kemal",
            discussed_on: civil::date(2026, 11, 14),
            notes: "Çukurova betimlemeleri uzun uzun konuşuldu.",
        },
    ])
    .await?;

    Ok(())
}
```

Burası da bir modül olduğu için `database/seeders/mod.rs` dosyasının en üstüne bildirimini ekliyoruz.

```rust
mod books;

pub use books::books;
```

`create!` makrosu ile ilgili önemli bir detayı vurgulamak istiyorum. Bu makro zorunlu sütunları **derleme zamanında** denetliyor. Bir kaydı oluştururken zorunlu alanlardan biri eksikse kod derlenmiyor. Denemek için kayıtlardan birindeki `author` satırını yorum satırı yapıp projeyi derleyelim.

```bash
cargo build
```

![Laravel Rust 09](/assets/images/2026/LaravelRust_09.png)

Hata mesajı eksik alanın adını açıkça söylüyor. Satırı düzeltip seed işlemini çalıştırabiliriz. Liste halinde verilen kayıtların hepsi tek bir transaction içinde ekleniyor. Biri hata verirse hepsi geri alınıyor.

```bash
laravel db:seed books
```

![Laravel Rust 10](/assets/images/2026/LaravelRust_10.png)

## Handler, Route ve React Sayfası

Kitapları listeleyecek handler fonksiyonu ile işe başlayalım. Yeri hazır, `src/http/handlers/books.rs` dosyasına yazabiliriz.

```rust
use laravel::inertia::{self, Page, props};

use crate::models::Book;

pub async fn index() -> laravel::Result<Page> {
    let books = Book::query().order_by(Book::discussed_on.desc()).get().await?;

    Ok(inertia::render("Books/Index", props! { books }))
}
```

`Book::discussed_on` tipli bir sütun. Yanlış yazılmış bir sütun adı ya da yanlış tipte bir karşılaştırma derleme hatası olarak geri dönüyor. Handler'ı kullanabilmek için `src/routes/web.rs` dosyasına bir route tanımı ekliyoruz.

```rust
use laravel::http::middleware::PreventRequestForgery;
use laravel::prelude::*;

use crate::http::handlers::{books, welcome};

pub fn routes(route: &mut Router) {
    route.get("/", welcome::show);
    route.get("books", books::index);

    route
        .fallback(async || laravel::abort(404))
        .without_middleware::<PreventRequestForgery>();
}
```

`inertia::render` içerisinde kullandığımız `"Books/Index"` adı `resources/js/pages/Books/Index.tsx` dosyasına karşılık geliyor. `props!` makrosuna verdiğimiz `books` değişkeni React tarafında aynı adla bir prop olarak karşımıza çıkıyor. Sade haliyle sayfa şöyle.

```tsx
import { Head, usePage } from '@inertiajs/react';

type Book = {
    id: number;
    title: string;
    author: string;
    discussed_on: string;
    notes: string | null;
};

export default function Index({ books }: { books: Book[] }) {
    const { name } = usePage<{ name: string }>().props;

    return (
        <>
            <Head title="Kitaplar" />
            <main>
                <h1>{name}</h1>
                <ul>
                    {books.map((book) => (
                        <li key={book.id}>
                            <p>{book.title}</p>
                            <p>
                                {book.author} · {new Date(book.discussed_on).toLocaleDateString('tr-TR')}
                            </p>
                            {book.notes && <p>{book.notes}</p>}
                        </li>
                    ))}
                </ul>
            </main>
        </>
    );
}
```

Rust tarafındaki `civil::Date` JSON'a `"2026-11-14"` biçiminde bir string olarak geliyor. TypeScript tipinde bu yüzden `string` kullandık. Sayfa başlığındaki `name` bilgisi ise `.env` dosyasındaki `APP_NAME` değerinden geliyor. Şablondaki `HandleInertiaRequests` middleware'i bu değeri her sayfaya ortak bir prop olarak gönderiyor. Uygulamayı çalıştırıp `/books` adresine gidelim.

![Laravel Rust 11](/assets/images/2026/LaravelRust_11.png)

Tasarıma aldırmayın. Kolayca CSS giydirip daha janjanlı bir hale getirebilir veya bu işi bir yapay zeka ajanına bırakabiliriz :D Benim gibi frontend bilmezler için yeterli.

## Titizlik

Laravel'in Rust ekosistemi ile buluşması birçok katı kuralı da beraberinde getiriyor. Hazır şablonda kodun formatlı yazılması bile CI hattındaki varsayılan adımlar arasında. Rust tarafında `cargo fmt --check` ve uyarıları da hata sayan `cargo clippy --all-targets -- -D warnings` çalışıyor. Ben de Rust kodundaki bir format sorunu yüzünden şu hatayı aldım.

![Laravel Rust 12](/assets/images/2026/LaravelRust_12.png)

Bunu düzelttikten sonra React tarafında benzer bir tanesi geldi.

![Laravel Rust 13](/assets/images/2026/LaravelRust_13.png)

Önyüz tarafında ayrıca Prettier veya ESLint bulunmuyor. Her ikisinin de işini **Vite Plus** aracı olan `vp check` üstleniyor. `vp` komutu projede yerel olarak kurulu olduğundan terminalde doğrudan görünmeyebilir. Şablonun tanımladığı npm script'leri ya da `npx vp` ile çalıştırılabiliyor. Bu nedenle push etmeden önce CI'ın yapacağı kontrolleri yerelde çalıştırmak epey zaman kazandırıyor.

```bash
cargo fmt
cargo clippy --all-targets -- -D warnings
npm run types:check
npm run check:fix
```

## Formu Kim Gönderebilir?

Şimdi kitap ekleme formuna geçelim. Laravel for Rust'ta doğrulama bir tip ve en dikkat çekici yanı formu kimin gönderebileceğinin derleme zamanında zorunlu tutulması. Bunu PHP Laravel'deki `FormRequest` yaklaşımının tip güvenli bir versiyonu olarak düşünebiliriz. `src/http/handlers/books.rs` dosyasına formdan gelen veriyi temsil eden bir struct ve iki yeni handler ekleyelim.

```rust
use laravel::inertia::{self, Page, props};
use laravel::model::create;
use laravel::prelude::*;
use laravel::time::civil::Date;

use crate::models::Book;

#[laravel::input(fills = Book)]
#[validate(anyone)]
pub struct StoreBook {
    #[validate(
        required.message(":Attribute boş bırakılamaz."),
        max_length(255).message(":Attribute en fazla :max karakter olabilir."),
        label = "Kitap adı",
    )]
    title: String,

    #[validate(
        required.message(":Attribute boş bırakılamaz."),
        max_length(255).message(":Attribute en fazla :max karakter olabilir."),
        label = "Yazar",
    )]
    author: String,

    #[validate(
        required.message(":Attribute boş bırakılamaz."),
        today_or_before.message(":Attribute ileri bir tarih olamaz."),
        invalid = "Geçerli bir tarih girin.",
        label = "Konuşulma tarihi",
    )]
    discussed_on: Date,

    #[validate(max_length(2000).message(":Attribute en fazla :max karakter olabilir."), label = "Notlar")]
    notes: Option<String>,
}

pub async fn create() -> Page {
    inertia::render("Books/Create", props! {})
}

pub async fn store(Valid(form): Valid<StoreBook>) -> laravel::Result<Redirect> {
    create!(Book { ..form }).await?;

    inertia::flash("toast", "Kitap deftere eklendi.")?;

    Ok(redirect!(index))
}
```

Burada konuşmamız gereken önemli şeyler var.

- `#[laravel::input(fills = Book)]` makrosu, `StoreBook` yapısını `Book` modelinin bir **fill struct**'ı yapıyor. Her alan modelde aynı adlı sütunu dolduruyor. `create!(Book { ..form })` ifadesindeki `..form` bu alanları yeni kayda kopyalıyor.
- Fill struct aynı zamanda bir beyaz liste görevi görüyor. Struct'ta olmayan bir alan *(örneğin elle eklenmiş bir `id=999`)* formla gönderilse bile yok sayılıyor. PHP Laravel'deki `$fillable` korumasının karşılığı diyebiliriz ama bu sefer işi tipin kendisi görüyor.
- `#[validate(anyone)]` doğrulamayı açan bir şey değil. Formu kimin gönderebileceğini söylüyor. Doğrulamayı alanların üzerindeki kurallar yapıyor.
- Varsayılan hata mesajları İngilizce. `label` alanın mesajlarda görünecek adını belirliyor, kurallara zincirlenen `.message(...)` ise metni değiştiriyor. `:Attribute` yer tutucusu etiketi büyük harfle başlatıyor, `:max` ise kuraldaki üst sınırı yazıyor. `invalid` ise alanın tipine uymayan değerler için gösteriliyor.
- Handler yalnızca doğrulamadan geçmiş veriyi `Valid<T>` olarak alıyor. Hata varsa handler hiç çalışmıyor ve kullanıcı hatalarla birlikte forma geri gönderiliyor.
- `redirect!(index)` bir URL değil, bir handler alıyor. Route'un adresini değiştirsek bile bu satır değişmiyor.

Yeni handler'ları da route tanımlarına ekleyelim.

```rust
route.get("books", books::index);
route.get("books/create", books::create);
route.post("books", books::store);
```

### Deney: anyone'u kaldıralım

İşte şimdi kayda değer bir noktaya geldik. `StoreBook` yapısındaki `#[validate(anyone)]` satırını kaldırıp kodu derleyelim.

![Laravel Rust 14](/assets/images/2026/LaravelRust_14.png)

Ta taa! Kod derlenmiyor. Doğrulanan her girdi tipi formu kimin gönderebileceğini söylemek zorunda. Dokümantasyona göre `anyone` dışında iki seçenek daha var. `authenticated` giriş yapmış kullanıcılar için geçerliyken, `authorize` ile kendi yazacağımız bir yetki fonksiyonu veya policy kullanabiliyoruz. PHP Laravel'de `authorize` metodunu yazmayı unutmak sessizce geçip gidebilecek bir şeyken burada derleyici bunu garanti altına alıyor. Bence serinin en etkileyici deneyi buydu.

## Form Sayfası

Formun kendisi için `resources/js/pages/Books/Create.tsx` dosyasını oluşturuyoruz. Stilleri ile birlikte bu kısmı otomatik modda çalışan Copilot'a bıraktım. Konuyu anlamak için önemli olan kısmı şöyle.

```tsx
import { Form, Head, Link } from '@inertiajs/react';

export default function Create() {
    return (
        <>
            <Head title="Kitap Ekle" />
            <main className="mx-auto max-w-2xl p-8">
                <h1 className="mb-6 text-2xl font-semibold">Kitap Ekle</h1>

                <Form action="/books" method="post" className="flex flex-col gap-4">
                    {({ errors, processing }) => (
                        <>
                            <label className="flex flex-col gap-1">
                                Kitap adı
                                <input name="title" className="rounded border p-2" />
                                {errors.title && <span className="text-sm text-red-600">{errors.title}</span>}
                            </label>

                            {/* author, discussed_on ve notes alanları da aynı şekilde */}

                            <button type="submit" disabled={processing}>
                                Kaydet
                            </button>
                        </>
                    )}
                </Form>
            </main>
        </>
    );
}
```

Inertia'nın `<Form>` bileşeni, sunucunun döndürdüğü doğrulama hatalarını `errors` nesnesi ile render fonksiyonuna veriyor. Formun gönderdiği alan adları *(`name="discussed_on"` gibi)* Rust tarafındaki struct alanları ile birebir aynı olmalı. CSRF korumasını ise şablon zaten kurmuş durumda. Inertia, cookie'deki token'ı isteğe kendiliğinden ekliyor. Liste sayfasına da forma giden bir link ve `inertia::flash` ile gönderilen bildirimi gösteren küçük bir blok ekledim.

```tsx
const { props, flash } = usePage<{ name: string }>();

// ...

{typeof flash.toast === 'string' && (
    <p role="status" className="mb-4 rounded bg-green-100 p-3 text-green-800">
        {flash.toast}
    </p>
)}
<Link href="/books/create" className="underline">
    + Kitap ekle
</Link>
```

Flash ile gönderilen değer props içinde değil sayfanın ayrı bir `flash` alanında geliyor. Bu sayede kullanıcı tarayıcının geri tuşu ile sayfaya döndüğünde bildirim tekrar görünmüyor. Önce linkin gelip gelmediğine bakalım.

![Laravel Rust 15](/assets/images/2026/LaravelRust_15.png)

Sonrasında üç farklı deneme yaptım. İlk olarak formu boş haliyle gönderdim.

![Laravel Rust 16](/assets/images/2026/LaravelRust_16.png)

Ardından kurala aykırı olarak ileri bir tarih seçip kayıt yapmayı denedim.

![Laravel Rust 17](/assets/images/2026/LaravelRust_17.png)

Geçerli bir veri girişi yapınca da toast mesajı görünüyor.

![Laravel Rust 18](/assets/images/2026/LaravelRust_18.png)

## Route Model Binding

Bir kitabın detay sayfasını eklerken framework'ün bir başka güzel özelliğini kullanacağız. `src/http/handlers/books.rs` dosyasına `show` isimli bir handler ekleyelim.

```rust
pub async fn show(book: Book) -> Page {
    inertia::render("Books/Show", props! { book })
}
```

Fonksiyonun içinde herhangi bir veritabanı sorgusu, `Option` kullanımı ya da HTTP 404 için bir kontrol yok. Dümdüz bir `Page` dönüyor. Route tanımı ise şöyle.

```rust
route.get("books/{book}", books::show);
```

Route'taki `{book}` parametresi, handler tarafındaki `Book` tipinin `snake_case` yazılmış hali. Dolayısıyla `BlogPost` gibi bir model söz konusu olsaydı parametre `{blog_post}` olmalıydı. İsimler uyuşmazsa framework kaydı bulamıyor.

![Laravel Rust 20](/assets/images/2026/LaravelRust_20.png)

Framework, `{book}` parametresine karşılık gelen kaydı veritabanından bulup handler'a enjekte ediyor. Kayıt yoksa *(`/books/999`)* ya da değer `i64` türüne çevrilemiyorsa *(`/books/abc`)* otomatik olarak 404 dönüyor.

![Laravel Rust 19](/assets/images/2026/LaravelRust_19.png)

Bu arada `books/create` ile `books/{book}` route'ları çakışmıyor. Sabit bir yol parçası her zaman parametreden önce eşleşiyor. Detay sayfasını `resources/js/pages/Books/Show.tsx` olarak ekledikten sonra `store` fonksiyonunu da yeni eklenen kitabın sayfasına yönlendirecek şekilde değiştirdim.

```rust
pub async fn store(Valid(form): Valid<StoreBook>) -> laravel::Result<Redirect> {
    let book = create!(Book { ..form }).await?;

    inertia::flash("toast", "Kitap deftere eklendi.")?;

    Ok(redirect!(show, &book))
}
```

`redirect!` makrosunun kullanıldığı yerde ne URL ne de `book.id` geçiyor. Makro, route tanımındaki `{book}` parametresini modelin anahtarı ile kendisi dolduruyor.

![Laravel Rust 21](/assets/images/2026/LaravelRust_21.png)

## Testler

Birim testsiz olmaz. Laravel for Rust, `#[laravel::test]` makrosu ile HTTP isteklerini simüle eden entegrasyon testleri yazmamıza olanak tanıyor. Neleri test edebiliriz? Yeni bir kitap eklendiğinde detay sayfasına yönlendirilip yönlendirilmediğimizi, detay sayfasının doğru kitabı gösterip göstermediğini ve olmayan kitaplar için 404 dönüp dönmediğini. `tests/books.rs` dosyasını aşağıdaki gibi yazabiliriz.

```rust
use app::http::handlers::books;
use app::models::Book;
use laravel::model::create;
use laravel::testing::prelude::*;
use laravel::time::civil;

#[laravel::test]
async fn storing_a_book_redirects_to_its_page(app: Application) -> laravel::Result<()> {
    let response = app
        .post("/books")
        .form([
            ("title", "Saatleri Ayarlama Enstitüsü"),
            ("author", "Ahmet Hamdi Tanpınar"),
            ("discussed_on", "2026-12-01"),
        ])
        .await;

    let book = Book::query()
        .filter(Book::title.eq("Saatleri Ayarlama Enstitüsü"))
        .first_or_fail()
        .await?;

    response.assert_redirect_to(route!(books::show, &book)?);

    Ok(())
}

#[laravel::test]
async fn a_book_page_shows_the_bound_book(app: Application) -> laravel::Result<()> {
    let book = create!(Book {
        title: "Tutunamayanlar",
        author: "Oğuz Atay",
        discussed_on: civil::date(2026, 9, 12),
    })
    .await?;

    app.get(format!("/books/{}", book.id))
        .await
        .assert_inertia()
        .component("Books/Show")
        .equals("book.title", "Tutunamayanlar");

    Ok(())
}

#[laravel::test]
async fn unknown_or_malformed_book_ids_return_404(app: Application) {
    app.get("/books/999999").await.assert_not_found();
    app.get("/books/abc").await.assert_not_found();
}
```

Burada dikkat edilmesi gereken yerlerden birisi `src/testing.rs` dosyası. Buradaki `refresh_database()` çağrısı sayesinde her test kendi veritabanı kopyasında ve bir transaction içerisinde çalışıyor. Test bittiğinde yapılan değişiklikler geri alınıyor ve testler bu sayede paralel koşabiliyor. Ancak geri alınan transaction'lar otomatik artan sayacı sıfırlamadığından testlerde id değerlerini sabit yazmamak gerekiyor. Beklenen adresi elle yazmak yerine `route!` makrosunu testlerde de kullanabiliyoruz. Testleri yerel PostgreSQL üzerinde koşturalım.

```bash
docker start seyir-pg
set DATABASE_URL=postgres://postgres:password@127.0.0.1:5435/laravel

# Tüm testler için
cargo test
# Sadece books testleri için
cargo test --test books

set DATABASE_URL=
```

![Laravel Rust 22](/assets/images/2026/LaravelRust_22.png)

Yerelde sorun görünmüyordu ama CI hattındaki `clippy` adımı ilk denememde `app.get(&format!(...))` satırına takıldı. Test istemcisi string'in kendisini kabul ettiği için `&` işareti gereksizdi ve `-D warnings` ayarı bunu hata olarak yakaladı. Yukarıdaki kod düzeltilmiş hali.

![Laravel Rust 23](/assets/images/2026/LaravelRust_23.png)

## Kritik Bir Değişiklik: Alıntılar

Okurun Seyir Defteri'nin asıl içeriği kitaplar değil, satır aralarından çizilen alıntılar. Bir kitabın birden çok alıntısı olabilir. Yani klasik bir bire-çok *(one-to-many)* ilişki kuracağız. Önce yeni bir migration oluşturalım.

```bash
laravel make:migration create_quotes_table
```

![Laravel Rust 24](/assets/images/2026/LaravelRust_24.png)

```rust
use laravel::db::AnyTransaction;

pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("quotes", |table| {
            table.id();
            table.foreign_id("book_id").constrained().cascade_on_delete();
            table.text("body");
            table.integer("page").nullable();
            table.timestamps();
        })
        .await
}
```

`foreign_id("book_id").constrained()` ifadesi sütun adından `books` tablosunu kendisi çıkarıyor ve gerçek bir yabancı anahtar kısıtı oluşturuyor. `cascade_on_delete()` ise bir kitap silindiğinde alıntılarının da silinmesini sağlıyor.

```bash
laravel migrate
laravel migrate:status
```

![Laravel Rust 25](/assets/images/2026/LaravelRust_25.png)

Veritabanındaki bu bağı kod tarafında da kurmamız gerekiyor. Önce `src/models/quote.rs` dosyasını ekleyelim *(`mod.rs` içindeki bildirimleri unutmayalım)*.

```rust
use laravel::model::{BelongsTo, model};
use laravel::time::Timestamp;

use crate::models::Book;

#[model]
pub struct Quote {
    pub id: i64,
    pub book_id: i64,
    pub body: String,
    pub page: Option<i64>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,

    #[belongs_to]
    pub book: BelongsTo<Book>,
}
```

İlişkinin diğer yönü için `Book` modeline bir `has_many` alanı ekliyoruz.

```rust
#[has_many]
pub quotes: HasMany<Quote>,
```

İsimlendirme kuralları sayesinde parametre vermemize gerek kalmadı. `#[has_many]` alt tablodaki yabancı anahtarı model adından çıkarıyor *(`book_id`)*. `#[belongs_to]` ise alan adının sonuna `_id` ekliyor *(book -> book_id)*. İlişki alanları birer veritabanı sütunu değil ve değerleri ancak biz yüklediğimizde dolu oluyor. Bu nokta birazdan önemli hale gelecek.

### Alıntıları Kaydetmek ve Silmek

Alıntılar için ayrı bir handler dosyası olan `src/http/handlers/quotes.rs` dosyasını yazalım.

```rust
use laravel::inertia;
use laravel::model::create;
use laravel::prelude::*;

use crate::http::handlers::books;
use crate::models::{Book, Quote};

#[laravel::input(fills = Quote)]
#[validate(anyone)]
pub struct StoreQuote {
    #[validate(
        required.message(":Attribute boş bırakılamaz."),
        max_length(2000).message(":Attribute en fazla :max karakter olabilir."),
        label = "Alıntı",
    )]
    body: String,

    #[validate(
        min_value(1).message(":Attribute en az :min olabilir."),
        invalid = "Sayfa numarası bir tam sayı olmalı.",
        label = "Sayfa",
    )]
    page: Option<i64>,
}

pub async fn store(book: Book, Valid(form): Valid<StoreQuote>) -> laravel::Result<Redirect> {
    create!(book.quotes() { ..form }).await?;

    inertia::flash("toast", "Alıntı deftere işlendi.")?;

    Ok(redirect!(books::show, &book))
}

pub async fn destroy(book: Book, quote: Quote) -> laravel::Result<Redirect> {
    quote.delete().await?;

    inertia::flash("toast", "Alıntı silindi.")?;

    Ok(redirect!(books::show, &book))
}
```

`create!(book.quotes() { ..form })` satırında `book_id` hiç geçmiyor. İlişki metodu yabancı anahtarı kendisi dolduruyor. Formda da `book_id` diye bir alan yok. Biri isteğe elle eklese bile fill struct beyaz listesi sayesinde yok sayılıyor. Alıntının hangi kitaba gideceğini yalnızca URL'deki `{book}` belirliyor. `delete` metodunun modeli değer olarak tüketmesi de hoş bir detay. Silinmiş bir modeli yanlışlıkla kullanmaya çalışırsak Rust'ın sahiplik *(ownership)* kuralları kodu derletmiyor. Route tanımları ise şöyle.

```rust
route.post("books/{book}/quotes", quotes::store);
route
    .delete("books/{book}/quotes/{quote}", quotes::destroy)
    .scope_bindings();
```

Silme adresinde iki model olduğuna dikkat edelim. Akla şöyle bir soru gelebilir. `/books/1/quotes/6` adresindeki 6 numaralı alıntı 2 numaralı kitaba aitse ne olur? Varsayılan durumda framework iki parametreyi birbirinden bağımsız çözümlüyor. `scope_bindings()` çağrısı ise `{quote}` parametresinin `Book::quotes` ilişkisi üzerinden aranmasını sağlıyor. Alıntı o kitaba ait değilse cevap HTTP 404 oluyor ve handler hiç çalışmıyor. Bunu birazdan ispat edeceğiz.

### İlişkileri Yüklemek

Detay sayfasında alıntıları, liste sayfasında ise her kitabın kaç alıntısı olduğunu göstermek istiyoruz. Bunun için `index` ve `show` fonksiyonlarını güncelliyoruz.

```rust
pub async fn index() -> laravel::Result<Page> {
    let books = Book::query()
        .with_count(Book::quotes)
        .order_by(Book::discussed_on.desc())
        .get()
        .await?;

    Ok(inertia::render("Books/Index", props! { books }))
}

pub async fn show(mut book: Book) -> laravel::Result<Page> {
    book.load(Book::quotes.query(|quotes| quotes.order_by(Quote::created_at.desc())))
        .await?;

    Ok(inertia::render("Books/Show", props! { book }))
}
```

Detay sayfasında route model binding ile gelen kitaba alıntılarını `load` ile sonradan yüklüyoruz. Bu yüzden parametre `mut` olarak işaretlendi ve fonksiyon artık hata da dönebildiği için `laravel::Result<Page>` döndürüyor. Liste sayfasında ise `with_count` ile alıntıların kendisini çekmeden yalnızca sayıyoruz. Sonuç JSON'a `quotes_count` alanı olarak giriyor.

Burada framework'ün en dikkat çekici tasarım kararlarından biri karşımıza çıkıyor. **İlişkiler asla arka planda kendiliğinden yüklenmiyor.** Bunu bizzat deneyimledim. `load` çağrısının **üstüne** geçici olarak `tracing::info!("{} alıntı var", book.quotes.len());` satırını ekleyip bir kitap sayfasını açtığımda uygulama aşağıdaki mesajla paniğe düştü.

```text
panic at src\http\handlers\books.rs:49:37: Book::quotes isn't loaded; add `.with(Book::quotes)` to the query
```

Uygulama sessizce yeni bir sorgu çalıştırmak yerine hatanın yerini ve çözümünü birlikte söylüyor. Böylece klasik N+1 sorgu problemi tasarım gereği engellenmiş oluyor. PHP Laravel'de bunun için `preventLazyLoading()` ayarını ayrıca açmak gerekirdi. Tabii hata derleme zamanında değil çalışma zamanında çıkıyor. Bir ilişkinin yüklenip yüklenmediğini derleyici bilemiyor.

### React Tarafı

`Book` tipi birkaç sayfada tekrar eder hale geldi ve yanına bir de `Quote` tipi eklenecekti. Bu tipleri `resources/js/types/models.ts` dosyasında topladım.

```ts
export type Quote = {
    id: number;
    book_id: number;
    body: string;
    page: number | null;
};

export type Book = {
    id: number;
    title: string;
    author: string;
    discussed_on: string;
    notes: string | null;
    quotes?: Quote[];
    quotes_count?: number;
};
```

`quotes` ve `quotes_count` alanlarını `?` ile isteğe bağlı olarak işaretledik. Bunun sebebi kitabın alıntısının olmaması değil, bu alanların yalnızca handler onları istediğinde JSON'a girmesi. Rust tarafında yüklenmemiş ilişkiler serileştirilen çıktıya hiç eklenmiyor. Liste sayfasında `quotes_count` geliyor ama `quotes` gelmiyor. Detay sayfasında ise tam tersi. Detay sayfasına alıntı ekleme formunu ve alıntıların listesini ekledim. Önemli kısımlar şöyle.

```tsx
<Form action={`/books/${book.id}/quotes`} method="post" resetOnSuccess className="mb-6 flex flex-col gap-3">
    {({ errors, processing }) => (
        <>
            <textarea name="body" rows={3} placeholder="Satır arasından..." className="rounded border p-2" />
            {errors.body && <span className="text-sm text-red-600">{errors.body}</span>}

            <input type="number" name="page" placeholder="Sayfa (isteğe bağlı)" className="w-48 rounded border p-2" />
            {errors.page && <span className="text-sm text-red-600">{errors.page}</span>}

            <button type="submit" disabled={processing}>
                Alıntıyı ekle
            </button>
        </>
    )}
</Form>

<ul className="flex flex-col gap-3">
    {(book.quotes ?? []).map((quote) => (
        <li key={quote.id}>
            <p className="italic">“{quote.body}”</p>
            <span>{quote.page ? `s. ${quote.page}` : ''}</span>
            <Link href={`/books/${book.id}/quotes/${quote.id}`} method="delete" as="button" preserveScroll>
                Sil
            </Link>
        </li>
    ))}
</ul>
```

`resetOnSuccess` alıntı başarıyla kaydedilince formu temizliyor. `Link` bileşeni ise `method="delete"` ile bir `DELETE` isteği gönderen bir düğmeye dönüşüyor. İşte henüz okumakta olduğum Maniac kitabından bir alıntı.

![Laravel Rust 26](/assets/images/2026/LaravelRust_26.png)

Alıntı sayıları da liste sayfasında görülebiliyor.

![Laravel Rust 27](/assets/images/2026/LaravelRust_27.png)

Ekran görüntülerinde terminale düşen bir uyarı dikkatimi çekti. Bazı sorgular SQLite tarafında 1 saniyeyi aştığında `sqlx::query: slow statement` şeklinde bir uyarı log'lanıyor. Bu uyarıyı Laravel değil, altta çalışan sqlx kütüphanesi üretiyor. Laravel tarafında bunun karşılığı `db::listen` ile kendi sorgu dinleyicimizi yazmak. Bir de Windows'a özgü küçük bir not. `laravel dev` ile birlikte çalışan kuyruk işçisi, sunucu çalışırken aynı `.exe` dosyasını yeniden derlemeye çalıştığında dosya kilitli olduğu için hata verebiliyor. Henüz kuyruk kullanmadığımız için bir etkisi yok ama kuyruklara geçildiğinde akılda tutmak lazım.

## Birisi scope_bindings Satırını Silerse

Alıntılar için de iki test yazdım. Birincisi alıntının doğru kitaba kaydedildiğini, ikincisi ise başka bir kitabın adresi üzerinden alıntı silinemediğini kontrol ediyor. İkincisi özellikle önemli, çünkü `scope_bindings` güvenlikle ilgili bir davranış.

```rust
#[laravel::test]
async fn a_quote_cannot_be_deleted_through_another_book(app: Application) -> laravel::Result<()> {
    let first = create!(Book {
        title: "İnce Memed",
        author: "Yaşar Kemal",
        discussed_on: civil::date(2026, 11, 14),
    })
    .await?;

    let second = create!(Book {
        title: "Kürk Mantolu Madonna",
        author: "Sabahattin Ali",
        discussed_on: civil::date(2026, 10, 10),
    })
    .await?;

    let quote = create!(first.quotes() { body: "Çukurova'nın sıcağı..." }).await?;

    app.delete(format!("/books/{}/quotes/{}", second.id, quote.id))
        .await
        .assert_not_found();

    assert_eq!(first.quotes().count().await?, 1);

    Ok(())
}
```

`book.quotes().count()` ifadesi ilişki metodunu bir sorgu olarak kullanıyor ve alıntıları yüklemeden doğrudan veritabanında sayıyor. Testi yazdıktan sonra route tanımındaki `.scope_bindings()` satırını bilerek kaldırıp testleri koşturdum.

![Laravel Rust 28](/assets/images/2026/LaravelRust_28.png)

Gözünüzden kaçmamıştır, test kırmızı bayrak kaldırdı. Peki bu ne anlama geliyor? Senaryo şu: Kötü niyetli birisi alıntı silme adresindeki `{book}` parametresini değiştirerek başka bir kitaba ait alıntıyı silmeye çalışıyor. `scope_bindings` olmadan bu mümkün oluyor. Bu durumu birim testin dışında ekrandan da göstermek istedim ve basit bir laboratuvar sayfası tasarladım.

### Sadece Yerelde Yaşayan Bir Laboratuvar

Laboratuvar sayfası bir öğretim aracı, uygulamanın parçası değil. Bu yüzden üretim ortamına hiç çıkmamalı. Önce sayfayı besleyen handler'ı `src/http/handlers/lab.rs` dosyasına yazalım.

```rust
use laravel::inertia::{self, Page, props};

use crate::models::Book;

pub async fn scope_bindings() -> laravel::Result<Page> {
    let books = Book::query().with(Book::quotes).order_by(Book::title).get().await?;

    Ok(inertia::render("Lab/ScopeBindings", props! { books }))
}
```

Bu sefer tek bir modelle değil bir listeyle çalıştığımız için `load` yerine `with` kullanıyoruz. Kaç kitap olursa olsun alıntılar tek bir ek sorgu ile geliyor. Route tanımını ise ayrı bir dosyaya, `src/routes/lab.rs` içerisine koydum.

```rust
use laravel::prelude::*;

use crate::http::handlers::lab;

pub fn routes(route: &mut Router) {
    route.get("lab/scope-bindings", lab::scope_bindings);
}
```

İşin püf noktası `src/app.rs` dosyasında. `with_routing` metoduna verilen closure'ın ikinci argümanı uygulamanın yapılandırması. Bunu kullanarak route'ları ortama göre kaydedebiliyoruz.

```rust
.with_routing(|routing, config| {
    routing
        .web(routes::web::routes)
        .api(routes::api::routes)
        .channels(routes::channels::routes)
        .health("/up");

    if config.app.env.is_local() {
        routing.web(routes::lab::routes);
    }
})
```

Şablonda `|routing, _|` olarak gelen kısmı `|routing, config|` olarak değiştirdiğimize dikkat edelim. Böylece laboratuvar route'u yalnızca `APP_ENV=local` olduğunda kaydediliyor. Üretim ortamında bu adres gizlenmiş değil, hiç tanımlı değil. Testler `testing` ortamında çalıştığı için CI da bundan etkilenmiyor.

Sayfanın kendisini *(`resources/js/pages/Lab/ScopeBindings.tsx`)* yazmak benim için epey zahmetli olacaktı. Ne yapması ve neyi simüle etmesi gerektiğini biliyordum, bu tarifi Claude Opus'a verdim. Sayfada iki açılır liste *(adresteki kitap ve silinecek alıntı)*, gönderilecek URL'nin canlı bir önizlemesi, seçilen alıntının o kitaba ait olup olmadığını söyleyen bir etiket ve veritabanının son halini gösteren bir tablo var. Dikkat çekici kısım isteğin gönderilme şekli.

```tsx
function xsrfToken(): string {
    const cookie = document.cookie.split('; ').find((part) => part.startsWith('XSRF-TOKEN='));

    return cookie ? decodeURIComponent(cookie.slice('XSRF-TOKEN='.length)) : '';
}

async function send() {
    const response = await fetch(url, {
        method: 'DELETE',
        headers: { 'X-XSRF-TOKEN': xsrfToken() },
        redirect: 'manual',
    });

    if (response.status === 404) {
        setResult({ outcome: 'blocked', url, foreign, code: 404 });
    } else if (response.type === 'opaqueredirect') {
        setResult({ outcome: 'deleted', url, foreign, code: 302 });
    } else {
        setResult({ outcome: 'unexpected', url, foreign, code: response.status });
    }

    router.reload({ only: ['books'] });
}
```

İstek Inertia ile değil tarayıcının `fetch` fonksiyonu ile gönderiliyor. Inertia başarılı bir silmeden sonra yönlendirmeyi takip edip bizi kitap sayfasına götürürdü. `redirect: 'manual'` sayesinde sayfadan ayrılmadan yalnızca sonucu okuyoruz. `fetch` CSRF cookie'sini kendisi okumadığından Inertia'nın arka planda yaptığını elle yapıp `XSRF-TOKEN` değerini `X-XSRF-TOKEN` başlığı ile geri gönderiyoruz. Böylece istek gerçek bir kullanıcının isteğinden farksız oluyor ve ölçtüğümüz tek şey `scope_bindings` davranışı. `router.reload({ only: ['books'] })` ise sayfayı baştan açmadan sadece `books` prop'unu yeniliyor. Liste sayfasına da yalnızca geliştirme ortamında görünen bir link ekledim. `import.meta.env.DEV` değeri üretim paketinde `false` olduğundan bu kod pakete hiç girmiyor.

```tsx
{import.meta.env.DEV && (
    <Link href="/lab/scope-bindings" className="text-sm text-red-700 underline">
        🧪 Laboratuvar
    </Link>
)}
```

### Simülasyon

Hazırlıklar tamam. `laravel dev` ile uygulamayı başlatıp `http://127.0.0.1:8000/lab/scope-bindings` adresine gidelim. `scope_bindings` etkin durumda *(varsayılan halimiz)*. Adresteki kitap olarak bir kitabı seçerken alıntı olarak başka bir kitabın alıntısını seçiyorum. Örneğin Fundamentals of Software Architecture kitabına ait olmayan bir alıntıyı bu kitap üzerinden silmeye çalışıyorum. Arayüz seçilen alıntının adresteki kitaba ait olmadığını belirtiyor.

![Laravel Rust 29](/assets/images/2026/LaravelRust_29.png)

İsteği gönderelim. Framework alıntıyı bu kitabın alıntıları arasında bulamadığı için HTTP 404 dönüyor ve handler hiç çalışmıyor.

![Laravel Rust 30](/assets/images/2026/LaravelRust_30.png)

Silinmek istenen alıntı ile kitap doğru eşleşiyorsa silme işlemi sorunsuz gerçekleşiyor. Bu zaten beklediğimiz davranış.

![Laravel Rust 31](/assets/images/2026/LaravelRust_31.png)

Şimdi `web.rs` dosyasındaki `scope_bindings` çağrısını kaldırıp aynı denemeyi tekrarlayalım. Artık koruma devrede değil.

![Laravel Rust 32](/assets/images/2026/LaravelRust_32.png)

Kitaba ait olmayan alıntı herhangi bir engelle karşılaşmadan siliniyor. Üstelik sunucu işlemi başarılı sayıp yönlendiriyor ve normal bir senaryoda kullanıcıya "Alıntı silindi." diye bir de başarı mesajı gösteriliyor. Asıl tehlike bu sessizlikte. Saldırının izi kullanıcının baktığı sayfada değil, başka bir kitabın sayfasında kalıyor. Bu deney, iç içe kaynaklarda yetki kontrolünün neden handler'a değil route tanımına konduğunu da güzel açıklıyor. Kontrol handler'dan önce çalışıyor ve handler hiç yanlış bir alıntı ile çağrılmıyor.

## Şu Ana Kadar Neler Öğrendim?

Küçük bir uygulama olmasına rağmen Okurun Seyir Defteri, Laravel for Rust'ın birçok önemli fikrine dokunmama vesile oldu. Kısaca toparlamak gerekirse;

- **Kurulum ve sürümler:** `laravel new --rust` Axum ve Tokio üzerine kurulu, Inertia ve React önyüzlü hazır bir iskelet üretiyor. Framework dokümantasyonu crate ile birlikte dağıtılıyor ve kurulu sürümün dokümanına bakmak gerekiyor. CLI'ın ürettiği dosyalara güvenmek en sağlıklısı.
- **Veritabanı:** Sürücü Cargo feature'ı ile derleme zamanında seçiliyor. İki sürücü birlikte açılabiliyor ve framework hangisini kullanacağını bağlantı adresinden anlıyor. Migration'lar binary'nin içine derleniyor ve sadece ileri gidiyor.
- **Model:** Düz bir struct `#[model]` ile ORM modeli oluyor. Tipli sütunlar ve zorunlu alanları denetleyen `create!` makrosu sayesinde pek çok hata derleme zamanında yakalanıyor.
- **Doğrulama ve yetki:** Doğrulama bir tip. Fill struct'lar beyaz liste görevi görüyor. Formu kimin gönderebileceğini söylemek zorunlu ve bu beyan yoksa kod derlenmiyor.
- **Routing:** Route'lara handler fonksiyonları ile bağlanılıyor. `redirect!` ve `route!` makroları URL'yi kendisi üretiyor. Route model binding modeli doğrudan handler'a getiriyor, `scope_bindings` ise iç içe kaynaklarda sahiplik kontrolü yapıyor. Route'lar ortama göre koşullu kaydedilebiliyor.
- **İlişkiler:** İlişkiler asla kendiliğinden yüklenmiyor ve N+1 problemi tasarım gereği engelleniyor. Tek model için `load`, liste için `with`, sadece saymak için `with_count` kullanılıyor. Yüklenmemiş ilişkiler JSON'a girmiyor.
- **Önyüz:** Rust modelleri Inertia üzerinden doğrudan React sayfalarına prop olarak gidiyor. Tip güvenli URL üretimi şimdilik Rust tarafıyla sınırlı.
- **Test ve kalite:** `#[laravel::test]` ile HTTP isteklerini simüle eden testler yazılabiliyor. Her test kendi transaction'ında çalışıyor. CI hattı formattan clippy uyarılarına kadar oldukça titiz.

Kuyruk işleri, günlere yayılabilen kalıcı workflow'lar, `task::try_join!` ile eşzamanlı işler, kimlik doğrulama ve policy'ler ise henüz dokunmadığım konular. Belki bir sonraki yazının konusu olurlar. Yapay zeka ajanları ile çalışmaya göre tasarlanmış bir framework'ü, tasarım işlerini de büyük ölçüde ajanlara bırakarak denemek ayrıca keyifliydi. Umarım sizler için de faydalı bir pratik olur. Böylece geldik bir maceramızın daha sonuna. Tekrardan görüşünceye dek hepinize mutlu günler dilerim.

- Github Kaynağı: [https://github.com/buraksenyurt/laravel-rust-hw](https://github.com/buraksenyurt/laravel-rust-hw)
- [Orijinal Kaynak](https://www.buraksenyurt.com/post/laravel-for-rust-ile-okurun-seyir-defteri1)
