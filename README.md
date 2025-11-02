# 📚 Kütüphane Yönetim Sistemi (Library Management System)

![Java](https://img.shields.io/badge/Java-17-orange)
![Hibernate](https://img.shields.io/badge/Hibernate-6.2.7-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-blue)
![JPA](https://img.shields.io/badge/JPA-3.1.0-red)

Patika+ Full Stack Web Development Bootcamp kapsamında geliştirilmiş, JPA/Hibernate kullanarak veritabanı ilişkilerini yöneten bir kütüphane yönetim sistemi uygulamasıdır.

## 📋 İçindekiler

- [Proje Hakkında](#-proje-hakkında)
- [Özellikler](#-özellikler)
- [Teknolojiler](#-teknolojiler)
- [Veritabanı Yapısı](#-veritabanı-yapısı)
- [Kurulum](#-kurulum)
- [Kullanım](#-kullanım)
- [Entity İlişkileri](#-entity-i̇lişkileri)
- [Örnek Veriler](#-örnek-veriler)
- [Proje Yapısı](#-proje-yapısı)

## 🎯 Proje Hakkında

Bu proje, bir kütüphane yönetim sisteminin temel işlevlerini simüle eder. JPA (Jakarta Persistence API) ve Hibernate ORM kullanarak veritabanı işlemlerini yönetir. Proje, Object-Relational Mapping (ORM) kavramlarını ve veritabanı ilişkilerini (One-to-Many, Many-to-One, Many-to-Many) uygulamalı olarak gösterir.

## ✨ Özellikler

- ✅ **Yazar Yönetimi**: Yazar bilgilerini kaydetme ve yönetme
- ✅ **Yayınevi Yönetimi**: Yayınevi bilgilerini saklama
- ✅ **Kategori Yönetimi**: Kitap kategorilerini organize etme
- ✅ **Kitap Yönetimi**: Kitap bilgilerini ve stok takibini yapma
- ✅ **Ödünç Alma İşlemleri**: Kitap ödünç alma ve iade kayıtlarını tutma
- ✅ **İlişkisel Veritabanı**: Karmaşık ilişkileri JPA ile yönetme
- ✅ **Otomatik Tablo Oluşturma**: Hibernate ile veritabanı şemasını otomatik oluşturma

## 🛠 Teknolojiler

| Teknoloji | Versiyon | Açıklama |
|-----------|----------|----------|
| **Java** | 17 | Programlama dili |
| **Hibernate** | 6.2.7.Final | ORM framework |
| **JPA** | 3.1.0 | Jakarta Persistence API |
| **PostgreSQL** | 15+ | İlişkisel veritabanı |
| **Maven** | 3.x | Bağımlılık yönetimi |

## 🗄 Veritabanı Yapısı

Sistem aşağıdaki tablolardan oluşmaktadır:

### 1. **authors** (Yazarlar)
```sql
- author_id (PK)
- author_name
- birth_date
- country
```

### 2. **publishers** (Yayınevleri)
```sql
- publisher_id (PK)
- publisher_name
- establishment_year
- address
```

### 3. **categories** (Kategoriler)
```sql
- category_id (PK)
- category_name
- description
```

### 4. **books** (Kitaplar)
```sql
- book_id (PK)
- book_name
- publication_year
- stock
- author_id (FK)
- publisher_id (FK)
```

### 5. **book_borrowings** (Ödünç Alma Kayıtları)
```sql
- borrowing_id (PK)
- borrower_name
- borrowing_date
- return_date
- book_id (FK)
```

### 6. **book_category** (Kitap-Kategori İlişki Tablosu)
```sql
- book_id (FK)
- category_id (FK)
```

## 📥 Kurulum

### Gereksinimler

- **JDK 17** veya üzeri
- **PostgreSQL 15** veya üzeri
- **Maven 3.x**
- **IntelliJ IDEA** (önerilen) veya herhangi bir Java IDE

### Adım 1: Depoyu Klonlayın

```bash
git clone https://github.com/kullaniciadi/library-management-system.git
cd library-management-system
```

### Adım 2: PostgreSQL Veritabanını Oluşturun

PostgreSQL'e bağlanın ve veritabanını oluşturun:

```sql
CREATE DATABASE library_db;
```

### Adım 3: Veritabanı Bağlantı Ayarları

`src/main/resources/META-INF/persistence.xml` dosyasını açın ve gerekirse bağlantı bilgilerini güncelleyin:

```xml
<property name="jakarta.persistence.jdbc.url" value="jdbc:postgresql://localhost:5432/library_db"/>
<property name="jakarta.persistence.jdbc.user" value="postgres"/>
<property name="jakarta.persistence.jdbc.password" value="postgres"/>
```

### Adım 4: Maven Bağımlılıklarını İndirin

```bash
mvn clean install
```

### Adım 5: Uygulamayı Çalıştırın

IntelliJ IDEA'da:
1. `Main.java` dosyasını açın
2. Sağ tıklayın ve **"Run 'Main.main()'"** seçeneğini seçin

Komut satırından:
```bash
mvn exec:java -Dexec.mainClass="com.patika.library.Main"
```

## 💻 Kullanım

### İlk Çalıştırma

Uygulama ilk kez çalıştırıldığında:
1. Hibernate otomatik olarak gerekli tabloları oluşturur
2. Örnek veriler veritabanına eklenir
3. Konsola başarı mesajı yazdırılır

### Konsol Çıktısı

```
Veritabanı tabloları başarıyla oluşturuldu ve örnek veriler eklendi!

PostgreSQL'de 'library_db' veritabanını kontrol edin.

Oluşturulan tablolar:
1. authors
2. publishers
3. categories
4. books
5. book_borrowings
6. book_category (Many-to-Many ara tablo)
```

### Veritabanını Kontrol Etme

PostgreSQL'de verileri kontrol etmek için:

```sql
-- Tüm yazarları listele
SELECT * FROM authors;

-- Tüm kitapları yazar bilgileriyle birlikte listele
SELECT b.book_name, a.author_name, p.publisher_name 
FROM books b
JOIN authors a ON b.author_id = a.author_id
JOIN publishers p ON b.publisher_id = p.publisher_id;

-- Ödünç alınan kitapları listele
SELECT bb.borrower_name, b.book_name, bb.borrowing_date, bb.return_date
FROM book_borrowings bb
JOIN books b ON bb.book_id = b.book_id;

-- Kitapların kategorilerini listele
SELECT b.book_name, c.category_name
FROM books b
JOIN book_category bc ON b.book_id = bc.book_id
JOIN categories c ON bc.category_id = c.category_id;
```

## 🔗 Entity İlişkileri

### 1. One-to-Many İlişkiler

#### Author ↔ Book
- Bir yazar birden fazla kitap yazabilir
- Her kitabın bir yazarı vardır

```java
@Entity
public class Author {
    @OneToMany(mappedBy = "author")
    private List<Book> books;
}

@Entity
public class Book {
    @ManyToOne
    @JoinColumn(name = "author_id")
    private Author author;
}
```

#### Publisher ↔ Book
- Bir yayınevi birden fazla kitap yayınlayabilir
- Her kitabın bir yayınevi vardır

```java
@Entity
public class Publisher {
    @OneToMany(mappedBy = "publisher")
    private List<Book> books;
}

@Entity
public class Book {
    @ManyToOne
    @JoinColumn(name = "publisher_id")
    private Publisher publisher;
}
```

#### Book ↔ BookBorrowing
- Bir kitap birden fazla kez ödünç alınabilir
- Her ödünç alma işlemi bir kitaba aittir

```java
@Entity
public class Book {
    @OneToMany(mappedBy = "book")
    private List<BookBorrowing> borrowings;
}

@Entity
public class BookBorrowing {
    @ManyToOne
    @JoinColumn(name = "book_id")
    private Book book;
}
```

### 2. Many-to-Many İlişki

#### Book ↔ Category
- Bir kitap birden fazla kategoriye ait olabilir
- Bir kategori birden fazla kitap içerebilir

```java
@Entity
public class Book {
    @ManyToMany
    @JoinTable(
        name = "book_category",
        joinColumns = @JoinColumn(name = "book_id"),
        inverseJoinColumns = @JoinColumn(name = "category_id")
    )
    private List<Category> categories;
}

@Entity
public class Category {
    @ManyToMany(mappedBy = "categories")
    private List<Book> books;
}
```

## 📊 Örnek Veriler

Uygulama çalıştırıldığında aşağıdaki örnek veriler otomatik olarak eklenir:

### Yazarlar
- Orhan Pamuk (1952-06-07, Türkiye)
- Elif Şafak (1971-10-25, Türkiye)

### Yayınevleri
- İletişim Yayınları (1982, İstanbul)
- Doğan Kitap (1974, İstanbul)

### Kategoriler
- Roman
- Edebiyat
- Tarih

### Kitaplar
- Kar (Orhan Pamuk, 2002, Stok: 15)
- Masumiyet Müzesi (Orhan Pamuk, 2008, Stok: 10)
- Aşk (Elif Şafak, 2009, Stok: 20)

### Ödünç Alma Kayıtları
- Ahmet Yılmaz - Kar kitabını ödünç aldı
- Ayşe Demir - Masumiyet Müzesi kitabını ödünç aldı (5 gün önce)
- Mehmet Kaya - Aşk kitabını ödünç aldı ve iade etti (10 gün önce alındı, 3 gün önce iade edildi)

## 📁 Proje Yapısı

```
PracticalLibraryManagementSystem/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── patika/
│   │   │           └── library/
│   │   │               ├── Main.java                 # Ana çalıştırma sınıfı
│   │   │               └── entity/
│   │   │                   ├── Author.java          # Yazar entity
│   │   │                   ├── Book.java            # Kitap entity
│   │   │                   ├── BookBorrowing.java   # Ödünç alma entity
│   │   │                   ├── Category.java        # Kategori entity
│   │   │                   └── Publisher.java       # Yayınevi entity
│   │   │
│   │   └── resources/
│   │       └── META-INF/
│   │           └── persistence.xml                   # JPA konfigürasyonu
│   │
│   └── test/
│       └── java/
│
├── pom.xml                                           # Maven bağımlılıkları
└── README.md                                         # Bu dosya
```

## 🎓 JPA Özellikleri

### Kullanılan Anotasyonlar

- `@Entity`: Sınıfı bir JPA entity olarak işaretler
- `@Table`: Veritabanı tablo adını belirtir
- `@Id`: Primary key alanını belirtir
- `@GeneratedValue`: Otomatik ID üretimini sağlar
- `@Column`: Kolon özelliklerini tanımlar
- `@OneToMany`: Bire-çok ilişkisini tanımlar
- `@ManyToOne`: Çoka-bir ilişkisini tanımlar
- `@ManyToMany`: Çoka-çok ilişkisini tanımlar
- `@JoinColumn`: Foreign key kolonunu belirtir
- `@JoinTable`: Many-to-Many için ara tablo tanımlar

### Hibernate Özellikleri

```xml
<!-- Otomatik tablo oluşturma/güncelleme -->
<property name="hibernate.hbm2ddl.auto" value="update"/>

<!-- SQL sorgularını konsola yazdırma -->
<property name="hibernate.show_sql" value="true"/>

<!-- SQL sorgularını formatlanmış şekilde gösterme -->
<property name="hibernate.format_sql" value="true"/>
```

## 🐛 Sorun Giderme

### Bağlantı Hatası
```
Hata: java.sql.SQLException: Connection refused
Çözüm: PostgreSQL servisinin çalıştığından emin olun
```

### Veritabanı Bulunamadı
```
Hata: database "library_db" does not exist
Çözüm: PostgreSQL'de library_db veritabanını oluşturun
```

### Maven Bağımlılıkları İndirilmedi
```
Çözüm: 
1. IntelliJ IDEA'da Maven sekmesini açın
2. "Reload All Maven Projects" butonuna tıklayın
3. Veya terminal: mvn clean install
```

## 📝 Notlar

- **Hibernate `update` modu**: Uygulama her çalıştırıldığında mevcut tabloları günceller, silmez
- **Cascade işlemleri**: Ana entity'ler silindiğinde ilişkili kayıtlar da otomatik silinir
- **Lazy loading**: İlişkili veriler sadece gerektiğinde yüklenir
- **Transaction yönetimi**: Tüm işlemler transaction içinde yapılır, hata durumunda rollback edilir

## 🚀 Geliştirme Önerileri

- [ ] REST API entegrasyonu ekle
- [ ] Spring Boot'a geçiş yap
- [ ] Kullanıcı arayüzü (GUI) ekle
- [ ] Kitap arama ve filtreleme özellikleri
- [ ] Gecikme ücreti hesaplama
- [ ] Kullanıcı yönetimi ve authentication
- [ ] Raporlama modülü
- [ ] Unit testler ekle

## 👨‍💻 Geliştirici

**Patika+ Full Stack Web Development Bootcamp**  
Proje: Week 12 - Library Management System

## 📄 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

---

**⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!**

